---
url: /mod/tcsh.md
---
# x tcsh

tcsh 具有可编程命令行 completion、命令行编辑和一些其他功能的 C shell。

本模块主要提供在 tcsh 上调用 x-cmd 工具集的支持；并增加 @gpt 与 chatgpt 聊天、LLM 生成 tcsh 命令等功能。

## 例子

修改 $HOME/.tcshrc 文件，向 tcsh 环境引入 x-cmd 工具集（包含 x 命令、c 命令、@gpt、逗号命令等）

```sh
x tcsh setup
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | 将 x-cmd 注入 tcsh 环境 |


### x tcsh setup

将 x-cmd 注入 tcsh 环境


- **使用**:

```sh
x tcsh setup|--setup
```