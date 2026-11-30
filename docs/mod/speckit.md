---
url: /mod/speckit.md
---
# x speckit

为 Spec Kit 设计的增强模块，帮助用户快速安装并使用其核心组件 Specify CLI（命令：specify）。

Spec Kit 是一个用于规范驱动开发（Spec-Driven Development）的工具，它可以引导开发者和 AI 工具规范化 “需求→计划→任务→实现” 的流程。

这套方法旨在消除“感觉式编程”带来的不确定性，确保开发过程的每一步都紧扣最初设定的目标，从而实现高度可预测、高质量的产出。

## 例子

在当前目录初始化（交互式选择 AI）

```sh
x speckit init
```

初始化 my-project 目录并指定 AI 为 claude

```sh
x speckit init my-project --ai claude
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x speckit init](/mod/speckit/init.md) | 从最新的模板初始化一个新的 Specify 项目（等同于 `x speckit specify init`） |
| [x speckit check](/mod/speckit/check.md) | 检查所有必需的工具是否已安装 |
| [x speckit specify](/mod/speckit/specify.md) | 使用 specify 命令 |
