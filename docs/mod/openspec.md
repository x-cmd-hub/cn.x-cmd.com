---
url: /mod/openspec.md
---
# x openspec

为 OpenSpec 设计的增强模块，帮助用户快速安装并使用 openspec。

OpenSpec 是一个轻量级的规范驱动框架，旨在通过规范化的 spec-driven 开发流程，协调人类与 AI 编码助手之间的协作。

它支持包括 Claude Code、Codex 和 Cursor 在内的十几种主流 AI 工具，运行无需任何 API 密钥，也无需依赖任何 MCP。

## 例子

初始化项目

```sh
x openspec init
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openspec init](/mod/openspec/init.md) | 初始化项目 |
| [x openspec update](/mod/openspec/update.md) | 更新 OpenSpec 指令文件 |
| [x openspec list](/mod/openspec/list.md) | 列出项目（默认为变更）。使用 --specs 列出规范。 |
| [x openspec view](/mod/openspec/view.md) | 显示规范和变更的交互式仪表板 |
| [x openspec change](/mod/openspec/change.md) | 管理 OpenSpec 变更提案 |
| [x openspec archive](/mod/openspec/archive.md) | 归档已完成的变更并更新主规范 |
| [x openspec spec](/mod/openspec/spec.md) | 管理和查看 OpenSpec 规范 |
| [x openspec validate](/mod/openspec/validate.md) | 验证变更和规范 |
| [x openspec show](/mod/openspec/show.md) | 显示变更或规范 |
