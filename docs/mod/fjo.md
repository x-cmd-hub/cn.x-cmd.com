---
url: /mod/fjo.md
---
# x fjo

在命令行管理 forgejo 工作


::: tip 交互环境中可使用 `x fjo init` 进行初始化配置，配置信息将存放于本地保存
亦可运行命令 `x fjo --cfg token=<token>` 添加私人令牌
:::


## 使用

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 当前命令运行所使用配置文件路径 |
| `--profile` &lt;name&gt; |  | 当前命令运行所使用配置信息名称 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--cur` | 当前会话默认值管理 |
| `--cfg` | fjo 配置管理 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x fjo repo](/mod/fjo/repo.md) | 仓库管理 |
| [x fjo issue](/mod/fjo/issue.md) | 仓库 issue 管理 |
| [x fjo user](/mod/fjo/user.md) | 用户管理 |
| [x fjo org](/mod/fjo/org.md) | 组织管理 |
| [x fjo team](/mod/fjo/team.md) | 团队管理 |
| [x fjo notification](/mod/fjo/notification.md) | 通知管理 |
| [x fjo avatar](/mod/fjo/avatar.md) | 用户地址薄管理 |
| [x fjo init](/mod/fjo/init.md) | 使用交互模式初始化配置 |
| [x fjo cl](/mod/fjo/cl.md) | `x fjo repo clone` 的简写别名 |
| [x fjo pr](/mod/fjo/pr.md) | 仓库 pull request 管理 |
