---
url: /mod/tea.md
---
# x tea

在命令行管理 gitea 工作


::: tip gitea 私人令牌获取: https://gitea.com/user/settings/applications
- 交互环境中可使用 `x tea init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x tea --cfg token=<token>` 添加私人令牌
:::


## 使用

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | tea 配置管理 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tea ddgo](/mod/tea/ddgo.md) | 使用 Duckduckgo 搜索 gitea.com 相关信息 |
| [x tea repo](/mod/tea/repo.md) | 仓库管理 |
| [x tea issue](/mod/tea/issue.md) | 仓库 issue 管理 |
| [x tea user](/mod/tea/user.md) | 用户管理 |
| [x tea org](/mod/tea/org.md) | 组织管理 |
| [x tea team](/mod/tea/team.md) | 团队管理 |
| [x tea notification](/mod/tea/notification.md) | notification 管理 |
| [x tea avatar](/mod/tea/avatar.md) | 用户地址薄管理 |
| [x tea init](/mod/tea/init.md) | 使用交互模式初始化配置 |
| [x tea cl](/mod/tea/cl.md) | `x tea repo clone` 的简写别名 |
