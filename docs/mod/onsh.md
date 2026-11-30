---
url: /mod/onsh.md
---
# x onsh

xonsh 是由 Python 驱动的 shell，能支持用户在命令行中混合使用 Python 和 shell 命令。

本模块主要提供在 xonsh 上调用 x-cmd 工具集的支持；并增加搜索 xon.sh 官网、免安装直接使用、LLM 生成 xonsh 命令等功能。


::: tip 在 xonsh 里，因为 `@<name>` 会被解释为 annotation，所以在不提供参数时 ( 例如 `@gemini` )，xonsh 会等待被装饰的函数。
用户可以输入 `;` 来避免这个问题，如 `@gemini ;`
:::


## 例子

修改 $HOME/.xonshrc 文件，向 xonsh 环境引入 x-cmd 工具集（包含 x 命令、c 命令、@gpt、逗号命令等）

```sh
x onsh setup
```

搜索 xon.sh 网站中关于 alias 的内容，并以交互表格形式展示搜索结果

```sh
x onsh : alias
```

启动 xonsh。若本地预先没有安装 xonsh，则会自动通过 x-cmd pkg 体系安装并使用 xonsh（该过程不会影响您的环境变量或依赖）

```sh
x onsh
```

## 使用

```sh
x onsh [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `xonsh` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | 修改 $HOME/.xonshrc 文件，向 xonsh 环境引入 x-cmd 工具集 |
| [x onsh ddgo](#x-onsh-ddgo) | 在 xon.sh 网站中搜索指定内容 |


### x onsh setup

修改 $HOME/.xonshrc 文件，向 xonsh 环境引入 x-cmd 工具集


- **使用**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

在 xon.sh 网站中搜索指定内容


- **使用**:

```sh
x onsh ddgo|: <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 内容 |
