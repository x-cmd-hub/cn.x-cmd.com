---
url: /mod/nu.md
---
# x nu

nushell 是由 Rust 驱动的 shell，提供现代风格的用户界面，并且支持强大的数据处理功能。

本模块主要提供在 nushell 上调用 x-cmd 工具集的支持；并增加搜索 nushell.sh 官网、免安装直接使用、LLM 生成 nushell 命令等功能。

## 例子

修改 'env.nu' 文件，向 nushell 环境引入 x-cmd 工具集（包含 x 命令、c 命令、@gpt、逗号命令等）

```sh
x nu --setup
```

搜索 nushell.sh 网站中关于 alias 的内容，并以交互表格形式展示搜索结果

```sh
x nu : alias
```

启动 nushell。若本地预先没有安装 nushell，则会自动通过 x-cmd pkg 体系安装并使用 nushell（该过程不会影响您的环境变量或依赖）

```sh
x nu
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | 将 x-cmd 注入 nushell 环境 |
| [x nu ddgo](#x-nu-ddgo) | 使用 DuckDuckGo 在 nushell 网站搜索相关信息 |


### x nu setup

将 x-cmd 注入 nushell 环境


- **使用**:

```sh
x nu setup|--setup
```

### x nu ddgo

使用 DuckDuckGo 在 nushell 网站搜索相关信息


- **使用**:

```sh
x nu ddgo|: <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 内容 |
