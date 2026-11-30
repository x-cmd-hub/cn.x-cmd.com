---
url: /mod/bwh.md
---
# x bwh

通过命令行管理您的 BandwagonHost VPS 服务器。
## 介绍



bwh 模块是由 x-cmd 团队基于 BandwagonHost API 使用 Shell 与 AWK 封装 BandwagonHost CLI 模块，旨在以轻便高效的方式管理 BandwagonHost 平台 的 VPS 服务器。



## 主要特点


- 作为 x-cmd 的模块之一，bwh 模块提供开箱即用的完整功能以及友好的命令行补全。
- bwh 模块在命令设计遵循 x-cmd CLI 的设计理念，从而保持与其它 x-cmd CLI 的使用一致性。
- 使用 x-cmd 的 TUI 体系，提供一致且易用的命令行交互界面。
- 对返回的信息进行筛选整合后，转换成可读性更好的呈现方式，提升用户体验。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bwh current](/mod/bwh/current.md) | 查看或修改当前 VPS 配置。 |
| [x bwh --cfg](/mod/bwh/--cfg.md) | 管理配置文件。 |
| [x bwh sshkey](/mod/bwh/sshkey.md) | 管理 VPS 的 SSH 密钥。 |
| [x bwh iso](/mod/bwh/iso.md) | 管理 VPS 的 ISO 镜像。 |
| [x bwh privateip](/mod/bwh/privateip.md) | 管理 VPS 的私有 IP 地址。 |
| [x bwh info](/mod/bwh/info.md) | 查看 VPS 的详细信息。 |
| [x bwh start](/mod/bwh/start.md) | 启动 VPS。 |
| [x bwh stop](/mod/bwh/stop.md) | 停止 VPS。 |
| [x bwh restart](/mod/bwh/restart.md) | 重启 VPS。 |
| [x bwh kill](/mod/bwh/kill.md) | 强制停止无响应的 VPS。谨慎使用！ |
| [x bwh unsuspend](/mod/bwh/unsuspend.md) | 取消因违反策略而被暂停的 VPS 的暂停状态。需要 `record_id`。 |
| [x bwh clonefromexternalserver](/mod/bwh/clonefromexternalserver.md) | 从外部来源克隆服务器。 |
| [x bwh sethostname](/mod/bwh/sethostname.md) | 设置 VPS 的新主机名。 |
| [x bwh setptr](/mod/bwh/setptr.md) | 为 VPS 的 IP 地址设置新的 PTR（反向 DNS）记录。 |
| [x bwh resetrootpassword](/mod/bwh/resetrootpassword.md) | 生成并设置 VPS 的新 root 密码。 |
| [x bwh reinstall](/mod/bwh/reinstall.md) | 重新安装 VPS 的操作系统。 |
| [x bwh sh](/mod/bwh/sh.md) | 在 VPS 上执行 shell 命令或脚本。 |
| [x bwh snapshot](/mod/bwh/snapshot.md) | 管理 VPS 的快照。 |
| [x bwh backup](/mod/bwh/backup.md) | 管理 VPS 的备份。 |
| [x bwh migrate](/mod/bwh/migrate.md) | 将您的 VPS 迁移到其他位置。 |
| [x bwh policyviolation](/mod/bwh/policyviolation.md) | 管理策略违规。 |
