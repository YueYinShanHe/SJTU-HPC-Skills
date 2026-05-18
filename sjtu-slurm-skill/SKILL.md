---
name: sjtu-slurm-skill
description: Log in to the SJTU HPC platform (also known as "交我算") as the user to perform job queries, submissions, cancellations, and data management. Use this skill when the user requests operations related to SJTU HPC, "交我算", or asks about SLURM jobs / partitions / storage on hpc.sjtu.edu.cn.
---

# sjtu-slurm-skill

## Overview

Use this skill to log in to the SJTU HPC (交我算) platform as the user, acting on their behalf to perform personal job queries, submissions, cancellations, and data management operations.

General Principles:

- **Risk-aware operations**: Deleting user's data and interrupting running jobs are risky operations. Before performing any risky operation, always confirm with the user that they clearly understand the impact of the operation and agree to its execution.
- **Private credentials**: All user credential files (SSH key, certificate, API token, etc.) should be stored in the credentials directory (default: `~/.sjtu-hpc/credentials`). **Do NOT store the user's plain-text password or include it in chat messages.**
- **Script location**: The helper scripts shipped with this skill live in `~/.claude/skills/sjtu-slurm-skill/scripts/`. Always invoke them by absolute path, e.g. `python ~/.claude/skills/sjtu-slurm-skill/scripts/req_token.py ...`.

## Quick Start

1. Ensure HPC API token file is available in the credentials directory. If not, request a new token.
2. For each user request, analyze whether you need to log in to an HPC entry node to perform the operation remotely. Ask clarifying questions if any part is ambiguous.
   - If the user wants to check storage quota usage or update their account (password, binding Email/jAccount, preferred contact method), call the HPC API directly with the token.
   - If the user is talking about a job or job data, you have to select an entry node to do remote operation. Continue with the steps below.
   - If the user wants a passwordless certificate for SSH login, refer to the [SSH keys and certificates section](#ssh-keys-and-certificates).
3. Ensure SSH keys and certificates are available in the credentials directory. If not, request a new SSH certificate for the user. Remind the user that requesting a certificate will trigger two-factor authentication.
4. For each user request that needs remote operation, identify the node group/partition the user is interested in and the operation type to select the correct entry node.
5. Use the SSH certificate to connect to the corresponding entry node based on the cluster and operation type, and execute the user's requested operations there.

## Ensure Token Available

Before calling any HPC API, ensure there is a valid token in the credentials directory. Go through the following steps:

1. Check whether `hpc_token` file exists in `~/.sjtu-hpc/credentials` (or the user-specified workspace). If it exists, go to step 2; otherwise go to step 3.
2. Try to refresh the token with:
   ```
   python ~/.claude/skills/sjtu-slurm-skill/scripts/refresh_token.py --workspace ~/.sjtu-hpc
   ```
   If success, the token is valid; skip the remaining steps. If the request is refused (token expired), continue to step 3. If the request reports an internal error, follow the [Error Handling section](#error-handling).
3. Tell the user you are going to request a new token and ask for their HPC username and password. To avoid password leak, advise the user to put the password in a text file rather than typing it in chat.
4. Call the script to request a new token:
   - If the user provided a password file, call:
     ```
     python ~/.claude/skills/sjtu-slurm-skill/scripts/req_token.py "username" "password" --workspace ~/.sjtu-hpc --textfile "uploaded_file_path"
     ```
     The script will delete the password file after a successful token save.
   - Otherwise, omit the `--textfile` option.

The token will be saved as `hpc_token` inside the credentials directory. If any script fails, follow the [Error Handling section](#error-handling).

## HPC API

Use these HPC API paths when the user wants to query storage quota usage or update their account:

- `GET /user`: query user's information.
  - Response includes all attributes defined by posixAccount plus additional fields like jAccount, email, user type, etc.
  - Example: `curl -L 'https://api.hpc.sjtu.edu.cn/user?name=userA&domain=pi' --header 'Authorization: Bearer ***'`
- `PATCH /user`: update user's information.
  - Only password, Email/jAccount, and preferred contact method can be updated by the user themselves.
  - Update requests will trigger two-factor authentication via JWB APP (交我办) or Email. Ask the user whether they are prepared to do the authentication before sending the request.
  - Consult the [online documentation](https://api.hpc.sjtu.edu.cn/doc/index.html#/) for calling conventions.
- `GET /quota`: query storage quota data for the user or their related group account.
  - Calling this API does not require authorization.
  - Always call it with an explicit `name` parameter.
  - If the user's request didn't specify which `quota_type` they need, query with `quota_type=account` and `quota_type=user` separately. The account name can be derived from the user's home path (the parent directory of the home directory). For example: `"home": "%H/home/acct-hpc/hpcrobot"` → account name `acct-hpc`.
  - Example: `curl -L 'https://api.hpc.sjtu.edu.cn/quota?quota_type=account&name=acct-example'`

Only these tasks should be done through the HPC API. **Do NOT try to use the API for any other user requirements.**

Use the token in the credentials directory if authorization is required. Ask for the user's HPC username if it has not been provided.

## Entry Node Selection Rules

Select the appropriate entry node based on the node group and operation type.

HPC has 3 node groups: `pi`, `sy` (思源), `kp` (鲲鹏). Partitions belong to node groups. If the user does not explicitly specify a node group but provides a target partition or storage, look it up from this table:

| node group | partition                                                      | storage    |
| ---------- | -------------------------------------------------------------- | ---------- |
| pi         | cpu, debug, dgx2, huge, 192c6t                                 | lustre     |
| kp         | debugarm, arm128c256g, scnet_arm                               |            |
| sy         | small, 64c512g, el9, debug64c512g, win32, a100, a800, debug100 | dssg(gpfs) |

Then select the entry node:

| business | node group | entry node               |
| -------- | ---------- | ------------------------ |
| job      | pi         | pilogin.hpc.sjtu.edu.cn  |
| job      | sy         | sylogin.hpc.sjtu.edu.cn  |
| job      | kp         | armlogin.hpc.sjtu.edu.cn |
| data     | pi, kp     | data.hpc.sjtu.edu.cn     |
| data     | sy         | sydata.hpc.sjtu.edu.cn   |

## SSH Keys and Certificates

SSH login to entry nodes requires the user's passwordless certificate. Store all credentials (tokens, SSH keys, certificates) in the credentials directory. If no certificate is available, request one:

1. Ask for the certificate owner: if you already asked for the username when requesting the token, reuse it. Otherwise ask for the user's HPC username.
2. Make sure the user is prepared: tell them that requesting the certificate will trigger two-factor authentication via JWB APP (交我办) or Email.
3. Call the synchronous script with a long timeout. Tell the user something like "Requesting certificate now, please check your JWB App (交我办) or Email...", then **immediately** call:
   ```
   python ~/.claude/skills/sjtu-slurm-skill/scripts/req_certificate.py <username> --workspace ~/.sjtu-hpc
   ```
   with `timeout >= 600s` because the script blocks while waiting for the user to complete two-factor authentication. **Do NOT wait for user confirmation before launching the script.**
4. **Handle errors**: after the script exits, check the exit code. If non-zero, follow the [Error Handling section](#error-handling).

The SSH key and certificate will be saved into the credentials directory.

If the user directly asks for the key or certificate file:

1. Check whether the valid time of the existing certificate meets the user's requirement. If not, request a new one with the `--valid-time` argument.
2. Check if there are any channel tools or skills that can send files directly to the user. List the candidates and ask which they prefer.
3. Send the private key and certificate file with the chosen method. Remind the user of the security sensitivity of these files and advise them never to use them in public environments.

## Error Handling

If any script execution or API call fails, parse the error message from stderr and inform the user with clear details:

- If the error message indicates "user have not set email or jAccount", **direct the user** to read the platform documentation: https://docs.hpc.sjtu.edu.cn/accounts/security.html . Ask them to follow the instructions to bind their second identity channel (jAccount or email).
- If the error message indicates an internal error, surface the session ID from the error message and suggest the user contact `hpc@sjtu.edu.cn` with that ID.

## Executing User-Requested Operations on Entry Nodes

Use the SSH key and certificate from the credentials directory to log in to the entry node and remotely execute commands:

```bash
ssh -i "~/.sjtu-hpc/credentials/id_ed25519" -o "CertificateFile=~/.sjtu-hpc/credentials/id_ed25519-cert.pub" user@entry_node "command"
```

(Use the actual path the user chose if they overrode `--workspace`.)

User data is distributed across multiple shared storage pools, and visible storage varies by node group. The storage where the user's home directory resides also differs:

| node group | mount point | storage information                                                                                              |
| ---------- | ----------- | ---------------------------------------------------------------------------------------------------------------- |
| pi, kp     | /lustre     | Hot storage, Lustre, user home directory is here                                                                 |
| sy         | /dssg       | Hot storage, GPFS, user home directory is here                                                                   |
| pi, sy, kp | /archive    | Cold storage A, NFS, for archived data, writable only on data and sydata nodes, read-only on other nodes         |
| pi, sy, kp | /vault      | Cold storage B, NFS, for archived data, writable only on data and sydata nodes, read-only on other nodes         |
| pi, sy, kp | /union      | mergerfs virtual filesystem, combines /archive and /vault, same read/write restrictions as the two cold storages |

User personal directory paths are consistent across storage pools. Replace the top-level path of the user's home directory with the target storage to get the corresponding personal directory path. For example: `/lustre/home/acct-hpc/hpcrobot` → `/archive/home/acct-hpc/hpcrobot`.

If the user is interested in platform status or personal jobs, use SLURM commands: `sinfo`, `squeue`, `sacct`, `seff`, `sbatch`, `scancel`, etc.

Due to different storage pool visibility across node groups, job data computed on a partition can only be viewed on entry nodes belonging to the corresponding node group. Each entry node only allows submitting jobs to partitions within its own node group.

Never use cold storage data directly for a job. If cold storage data is needed, transfer it to hot storage first.

Large-scale data transfers should be performed on `data.hpc.sjtu.edu.cn` and `sydata.hpc.sjtu.edu.cn`. To avoid connection loss, wrap remote transfer operations on data nodes with `tmux`. HPC has multiple cold storages, so before writing to cold storage, check the free space of the candidates and pick the one with the most free space. If the user asks about their data in cold storage and didn't specify which one, use the combined virtual filesystem `/union`.

## Resources

### scripts/

- `req_token.py`: Request a new bearer token from the HPC API. One-time setup that enables other operations.
- `refresh_token.py`: Refresh an existing bearer token to extend the session without re-authenticating.
- `req_certificate.py`: Request SSH key and certificate files using an existing token, for passwordless login to entry nodes.

All three scripts accept `--workspace WORKSPACE`. Credentials are read/written under `WORKSPACE/credentials`. Default workspace: `~/.sjtu-hpc`.
