---
url: /mod/pkgx.md
---
# x pkgx

pkgx 是一个独立、轻量的通用工具运行器 (Universal Tool Runner)，能帮助开发者在无需预先安装、配置的情况下，直接获取并运行任意开源工具。

它旨在解决开发环境的“版本”和“即时可用性”问题，其官网为 https://pkgx.dev/

## 例子

用交互式 APP 搜索所有可用的软件包，相当于 `x pkgx ls`

```sh
x pkgx
```

在不向系统安装或注册软件也不修改 PATH 的情况下，使用 bun 软件

```sh
x pkgx bun --eval 'console.log("hello world")'
```

在当前执行环境中添加 fzf，以便能直接执行 fzf 命令

```sh
eval "$(x pkgx +fzf)"
```

相当于 'pkgx --help' 命令

```sh
x pkgx -- --help
```

## 使用

```sh
x pkgx [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `pkgx` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pkgx --install](/mod/pkgx/--install.md) | 安装指定版本的 pkgx |
| [x pkgx --uninstall](/mod/pkgx/--uninstall.md) | 卸载 pkgx |
| [x pkgx --activate](/mod/pkgx/--activate.md) | 激活 pkgx |
| [x pkgx --deactivate](/mod/pkgx/--deactivate.md) | 取消激活 pkgx |
| [x pkgx --upgrade](/mod/pkgx/--upgrade.md) | 更新 pkgx 到最新版本 |
| [x pkgx ddgo](/mod/pkgx/ddgo.md) | 在 docs.pkgx.sh 网站中搜索指定内容 |
| [x pkgx ls](/mod/pkgx/ls.md) | 列出 pkgx 支持的包 |
| [x pkgx --](/mod/pkgx/--.md) | 直接运行 pkgx 命令 |
