---
url: /mod/fish.md
---
# x fish

fish（Friendly Interactive Shell）是一个智能且用户友好的命令行 shell。

本模块主要提供在 fish 上调用 x-cmd 工具集的支持；并增加搜索 fishshell.com 官网、免安装直接使用(TODO)、LLM 生成 fish 命令等功能。

## 例子

搜索在 fishshell.com 官网 上关于 alias 的内容，并显示搜索结果

```sh
x fish : alias
```

修改 $HOME/.config/fish/config.fish 文件，向 fish 环境引入 x-cmd 工具集；完成后，用户可在 fish 中使用 x-cmd 工具集 （ x 命令，c 命令，@gpt, 逗号命令 等等 ）

```sh
x fish setup
```

## 使用

```sh
x fish [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `fish` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | 将 x-cmd 注入 fish 环境 |
| [x fish ddgo](#x-fish-ddgo) | 在 fishshell.com 网站搜索相关信息 |


### x fish setup

将 x-cmd 注入 fish 环境


- **使用**:

```sh
x fish setup|--setup
```

### x fish ddgo

在 fishshell.com 网站搜索相关信息


- **使用**:

```sh
x fish ddgo|: <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 内容 |
