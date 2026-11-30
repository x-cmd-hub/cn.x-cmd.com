---
url: /mod/pandoc.md
---
# x pandoc

pandoc 是一个开源的文档转换工具，支持将多种文档格式相互转换，包括 Markdown、HTML、PDF 等。

本模块优先使用当前环境中的 pandoc 命令，若没有，将帮助用户自动下载并使用 pandoc。

## 例子

将 Markdown 文件转换为 HTML 文件

```sh
x pandoc -s input.md -o output.html
```

将网页内容转换为 Markdown 文件

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

列出所有支持的输入格式

```sh
x pandoc --list-input-formats
```

相当于 `pandoc --help` 命令

```sh
x pandoc -- -help
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pandoc --](/mod/pandoc/--.md) | 直接运行 pandoc 命令 |
