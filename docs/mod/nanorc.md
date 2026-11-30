---
url: /mod/nanorc.md
---
# x nanorc

一键配置 nano 语法高亮（支持 126 种文件类型）与推荐设置，可快速启用、更新或移除


::: tip 命令别名以便快速输入:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## 例子

设置带语法高亮的 nano 编辑器

```sh
x nanorc setup
```

移除 nano 配置

```sh
x nanorc tdown
```

列出已安装的语法文件

```sh
x nanorc ls
```

更新语法文件到最新版

```sh
x nanorc update
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | 设置 nano 语法高亮和配置 |
| [x nanorc tdown](#x-nanorc-tdown) | 移除 nano 配置和语法高亮文件 |
| [x nanorc update](#x-nanorc-update) | 更新 nano 语法高亮文件到最新版本 |
| [x nanorc ls](#x-nanorc-ls) | 列出已安装的 nano 语法高亮文件 |
| [x nanorc status](#x-nanorc-status) | 显示 nano 配置状态和内容 |


### x nanorc setup

设置 nano 语法高亮和配置


- **例子**:

下载并配置 nano 语法高亮文件

```sh
x nanorc setup
```

- **使用**:

```sh
x nanorc setup
```

### x nanorc tdown

移除 nano 配置和语法高亮文件


- **例子**:

清理所有由 setup 安装的 nano 配置文件

```sh
x nanorc tdown
```

- **使用**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

更新 nano 语法高亮文件到最新版本


- **例子**:

下载最新的语法高亮文件

```sh
x nanorc update
```

- **使用**:

```sh
x nanorc update
```

### x nanorc ls

列出已安装的 nano 语法高亮文件


- **例子**:

显示所有已安装的 nanorc 文件

```sh
x nanorc ls
```

- **使用**:

```sh
x nanorc ls
```

### x nanorc status

显示 nano 配置状态和内容


- **例子**:

显示 ~/.nanorc 状态及是否启用了 x-cmd 风格

```sh
x nanorc status
```

- **使用**:

```sh
x nanorc status
```