---
url: /mod/kimi.md
---
# x kimi

kimi-cli 是由 Moonshot AI 推出的开源命令行智能助手，旨在将传统命令行与 AI 编程能力深度融合，为开发者提供更高效的终端工作流体验。

本模块基于 kimi-cli 构建，提供安装、升级、卸载等一站式管理功能，同时优化了 CLI 工具的配置与使用流程，使用户能够更便捷地在本地终端启动和管理 Kimi CLI 工具。

## 例子

使用 Kimi Code

```sh
x kimi
```

升级 kimi-cli 到最新版本

```sh
x kimi --upgrade
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x kimi --install](/mod/kimi/--install.md) | 安装 kimi-cli 工具，使用 uv 包管理器和 Python 3.13 |
| [x kimi --upgrade](/mod/kimi/--upgrade.md) | 升级 kimi-cli 到最新版本 |
| [x kimi --uninstall](/mod/kimi/--uninstall.md) | 卸载 kimi-cli 工具及其相关依赖 |
| [x kimi init](/mod/kimi/init.md) | 使用交互模式初始化配置 |
| [x kimi --cur](/mod/kimi/--cur.md) | 当前会话默认值管理 |
| [x kimi --cfg](/mod/kimi/--cfg.md) | 配置管理，可管理 apikey、请求默认代理等配置 |
| [x kimi --](/mod/kimi/--.md) | 执行 kimi-cli 命令，如果未安装则自动安装 |
