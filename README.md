适配Claude code的上海交大HPC的skill，可以实现如下功能
  1. 账户管理(走 HPC API,只需 token)

  - 查询账户信息(jAccount 绑定、邮箱、用户类型等)
  - 修改密码、绑定 Email / jAccount、设置首选联系方式
  - 查询个人和组账户的存储配额(/lustre、/dssg 等)
  - ⚠️ 改账户信息会触发交我办 App 或邮箱的二次认证

  2. 凭据管理(本地脚本)

  - 申请新的 API token(req_token.py)
  - 刷新已有 token(refresh_token.py)
  - 申请 SSH 免密证书,有效期可指定(req_certificate.py)

  3. 作业管理(SSH 到对应登录节点)

  通过 pilogin / sylogin / armlogin 节点执行:
  - sinfo 查分区/节点状态
  - squeue 查队列
  - sacct / seff 查历史作业和资源利用率
  - sbatch 提交作业脚本
  - scancel 取消作业
  - 编辑、上传、调试作业脚本

  4. 数据管理(SSH 到 data 节点)

  - 在热存储 /lustre、/dssg 和冷存储 /archive、/vault、/union 之间迁移数据
  - 查询冷存储剩余空间,挑空间最多的写入
  - 大规模传输自动用 tmux 包起来,避免断线丢任务

  涉及不同节点组的注意点

  ┌──────────┬─────────┬─────────────┬─────────────┐
  │ 业务类型 │  pi 组  │ sy 组(思源) │ kp 组(鲲鹏) │
  ├──────────┼─────────┼─────────────┼─────────────┤
  │ 作业     │ pilogin │ sylogin     │ armlogin    │
  ├──────────┼─────────┼─────────────┼─────────────┤
  │ 数据     │ data    │ sydata      │ data        │
  └──────────┴─────────┴─────────────┴─────────────┘

  每个登录节点只能向自己节点组的分区提交作业,跨组数据可见性也有限制 — skill会自动根据你提到的分区或存储推断该用哪个节点。
