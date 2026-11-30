---
url: /mod/tmp.md
---
# x tmp

临时文件和目录管理工具，提供跨平台的临时文件操作。

支持获取临时路径、创建临时文件/目录、设置临时根目录等功能。

自动识别系统临时目录（$TMPDIR），保证跨平台兼容性。


::: tip 默认使用系统 $TMPDIR 环境变量作为临时目录。
可通过 `x tmp root set <path>` 设置自定义临时根目录。

使用 `x tmp root` 或 `x tmp root get` 查看当前设置。



**开发者注意**：带 `_` 后缀的子命令（path_, mkdir_, mkfile_, root_）为内部高效版本，

执行后结果存入 `x_` 变量而非输出到 stdout，适合在脚本中复用。

这些子命令不提供 help 和补全支持，以减少开销。
:::


## 例子

示例: 获取系统临时目录路径

```sh
x tmp path
```

示例: 获取指定子路径的完整临时路径

```sh
x tmp path myapp/logs
```

示例: 查看当前临时根目录（默认 get）

```sh
x tmp root
```

示例: 获取当前临时根目录

```sh
x tmp root get
```

示例: 设置自定义临时根目录

```sh
x tmp root set /var/tmp
```

示例: 在临时目录创建子目录

```sh
x tmp mkdir mydir
```

示例: 创建带随机后缀的临时目录

```sh
x tmp mkdir --prefix myapp
```

示例: 在临时目录创建空文件

```sh
x tmp mkfile myfile.txt
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tmp path](/mod/tmp/path.md) | 获取临时目录路径，可指定子路径 |
| [x tmp mkfile](/mod/tmp/mkfile.md) | 在临时目录创建空文件 |
| [x tmp mkdir](/mod/tmp/mkdir.md) | 创建临时子目录，支持 --prefix 创建随机目录 |
| [x tmp root](/mod/tmp/root.md) | 临时根目录管理（默认 get） |
