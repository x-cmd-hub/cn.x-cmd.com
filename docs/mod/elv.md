---
url: /mod/elv.md
---
# x elv

elvish 是使用 Go 开发的新型 shell，适合希望在命令行中进行复杂数据处理和交互操作的用户。

本模块主要提供在 elvish 上调用 x-cmd 工具集的支持；并增加搜索 elv.sh 官网、免安装直接使用、LLM 生成 elvish 命令等功能。

## 例子

向 elvish 环境引入 x-cmd 工具集（包含 x 命令、c 命令、@gpt、逗号命令等）

```sh
x elv --setup
```

搜索 elv.sh 网站中关于 alias 的内容，并以交互表格形式展示搜索结果

```sh
x elv : alias
```

启动 elvish。若本地预先没有安装 elvish，则会自动通过 x-cmd pkg 体系安装并使用 elvish（该过程不会影响您的环境变量或依赖）

```sh
x elv
```

## 使用

```sh
x elv [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `elvish` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | 向 elvish 环境引入 x-cmd 工具集，默认 是 all |
| [x elv ddgo](#x-elv-ddgo) | 在 elv.sh 网站中搜索指定内容 |


### x elv setup

向 elvish 环境引入 x-cmd 工具集，默认 是 all


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (默认) 一键引入 x-cmd 工具集到 elvish 环境（lib 目录下引入 a.elv 和 x.elv 两个文件），并修改 $HOME/.config/elvish/rc.elv 文件以引入 x-cmd 工具集 |
| [x elv setup mod](#x-elv-setup-mod) | 仅向 elvish 环境引入 x-cmd 的增强模块（lib 目录下引入 a.elv 和 x.elv 两个文件），但不自动在 rc.elv 引入（仅 lib 目录下引入 a.elv 和 x.elv 两个文件） |
| [x elv setup rc](#x-elv-setup-rc) | 仅修改 $HOME/.config/elvish/rc.elv 文件以引入 x-cmd 工具集（不会自动引入 lib 目录下的 a.elv 和 x.elv 两个文件） |


### x elv setup all

(默认) 一键引入 x-cmd 工具集到 elvish 环境（lib 目录下引入 a.elv 和 x.elv 两个文件），并修改 $HOME/.config/elvish/rc.elv 文件以引入 x-cmd 工具集


- **使用**:

```sh
x elv setup|--setup all
```

### x elv setup mod

仅向 elvish 环境引入 x-cmd 的增强模块（lib 目录下引入 a.elv 和 x.elv 两个文件），但不自动在 rc.elv 引入（仅 lib 目录下引入 a.elv 和 x.elv 两个文件）


- **使用**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

仅修改 $HOME/.config/elvish/rc.elv 文件以引入 x-cmd 工具集（不会自动引入 lib 目录下的 a.elv 和 x.elv 两个文件）


- **使用**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

在 elv.sh 网站中搜索指定内容


- **使用**:

```sh
x elv ddgo|: <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 内容 |
