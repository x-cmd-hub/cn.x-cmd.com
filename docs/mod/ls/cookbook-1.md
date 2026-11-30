---
url: /mod/ls/cookbook-1.md
---

# x ls - 查看目录或压缩包内容

## 查看当前目录内容

`x ls` 提供了交互式 APP，它能帮用户快速查看当前目录或特定路径下的内容，尤其适合调试时需要频繁查看目录内容的场景。

```sh
x ls
x ls ls ~/.x-cmd.root
```

![x ls (1)](/image/mod/ls.1_1.webp)

![x ls (2)](/image/mod/ls.1_2.webp)

在交互式 APP 中：
- 用户可以通过键盘按键快速切换不同的目录，并查看其中的文件及其基本信息。
- 在选择文件或目录按下回车键后，将提供下一步快捷操作菜单，如切换目录、删除文件等。

## 查看 PATH 引入目录的内容

在某些场景下，您可能需要查看系统中 PATH 环境变量所引入的目录，以分析环境变量配置或排查命令是否正确执行。

运行以下命令，将提供交互式 APP 查看系统中 PATH 环境变量所引入的目录与其内容。

```sh
x ls :path
```

![x ls :path](/image/mod/ls.1_3.webp)

## 查看压缩包内容

`x ls` 还提供了快速列出压缩包文件结构的功能，无需解压，以应对需要检查压缩包内容或确认压缩文件是否有效的场景。

```sh
x ls :/path/<压缩包文件名>.zip
x ls :/path/<压缩包文件名>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/image/mod/ls.1_4.webp)

::: tip
支持查看 .zip, .tar.gz 等常见压缩包格式
:::

---
[更多] 如果想进一步了解 ls 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/ls
