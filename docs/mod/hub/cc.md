---
url: /mod/hub/cc.md
---
# x hub cc

云端编译脚本为二进制文件（支持 Go、Gop、Zig），默认下载到当前目录

## 例子

云端编译脚本，二进制下载到当前目录

```sh
x hub cc <file>
```

编译并输出到指定路径

```sh
x hub cc -o <output_path> <file>
```

编译并安装到系统路径

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## 使用

```sh
x hub cc <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 需要编译的脚本文件路径 |
