---
url: /mod/cb.md
---
# x cb

Codeberg 命令行上的最佳拍档。


::: tip Codeberg 私人令牌获取: https://codeberg.org/user/settings/applications
- 交互环境中可使用 `x cb init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x cb --cfg token=<token>` 添加私人令牌
:::


## 使用

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | cb 配置管理 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cb ddgo](/mod/cb/ddgo.md) | 使用 Duckduckgo 搜索 codeberg.org 相关信息 |
| [x cb repo](/mod/cb/repo.md) | 仓库管理 |
| [x cb issue](/mod/cb/issue.md) | 仓库 issue 管理 |
| [x cb user](/mod/cb/user.md) | 用户管理 |
| [x cb org](/mod/cb/org.md) | 组织管理 |
| [x cb team](/mod/cb/team.md) | 团队管理 |
| [x cb notification](/mod/cb/notification.md) | notification 管理 |
| [x cb codeurl](/mod/cb/codeurl.md) | 获取 Codeberg 资源地址 |
| [x cb avatar](/mod/cb/avatar.md) | 用户地址薄管理 |
| [x cb init](/mod/cb/init.md) | 使用交互模式初始化配置 |
| [x cb cl](/mod/cb/cl.md) | `x cb repo clone` 的简写别名 |
| [x cb pr](/mod/cb/pr.md) | 仓库 pull request 管理 |
