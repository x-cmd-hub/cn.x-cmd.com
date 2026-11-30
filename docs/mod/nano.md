---
url: /mod/nano.md
---
# x nano

封装 nano 编辑器，提供自动按需安装功能。在 macOS 上检测到系统自带的 pico（伪装为 nano）时， 会自动切换到功能更完整的 GNU nano。支持所有原生 nano 命令行参数。


::: tip 若要将光标定位到文件的特定行，可在文件名前加上带 '+' 的行号。列号可在逗号后添加。
当文件名为 '-' 时，nano 从标准输入读取数据。
:::

::: tip 在 macOS 上，系统自带的 "nano" 实际上是 pico，无法加载 nanorc 配置文件。
此命令会自动检测 pico 并下载 GNU nano 直接使用，不影响系统。
:::


## 例子

使用 nano 编辑 myfile.txt 文件

```sh
x nano myfile.txt
```

打开文件并将光标定位到第 10 行

```sh
x nano +10 myfile.txt
```

打开文件并将光标定位到第 10 行第 5 列

```sh
x nano +10,5 myfile.txt
```

打开 nano 相关文档和资源链接菜单

```sh
x nano --open
```

## 使用

```sh
x nano <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `nano` 命令和参数 |
