---
url: /mod/gl.md
---
# x gl

在命令行管理 GitLab 工作


::: tip GitLab 私人令牌获取: https://gitlab.com/-/profile/personal_access_tokens
- 交互环境中可使用 `x gl --init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x gl --cfg token=<token>` 添加私人令牌
:::


## 使用

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | gl 配置管理 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl repo](/mod/gl/repo.md) | 仓库管理 |
| [x gl issue](/mod/gl/issue.md) | issue 管理 |
| [x gl user](/mod/gl/user.md) | 用户管理 |
| [x gl group](/mod/gl/group.md) | 团队管理 |
| [x gl deploy](/mod/gl/deploy.md) | 部署管理 |
| [x gl snippet](/mod/gl/snippet.md) | 项目代码段管理 |
| [x gl subgroup](/mod/gl/subgroup.md) | 子组管理 |
| [x gl avatar](/mod/gl/avatar.md) | 用户地址薄管理 |
| [x gl codeurl](/mod/gl/codeurl.md) | 获取 GitLab 资源地址 |
| [x gl init](/mod/gl/init.md) | 使用交互模式初始化配置 |
| [x gl cl](/mod/gl/cl.md) | `x gl repo clone` 的简写别名 |
| [x gl ddgo](/mod/gl/ddgo.md) | DuckDuckGo 搜索 GitLab 相关的信息列表 |
| [x gl mr](/mod/gl/mr.md) | `x gl repo mr` 的简写别名 |
