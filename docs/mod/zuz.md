---
url: /mod/zuz.md
---
# x zuz

该模块支持 tar, gz, xz, 7z, zst, zip, bz2, Z, rar(只支持解压) 等多种解压缩格式，优先使用系统软件，否则自动下载所需软件 ( 7zip，zstd，etc )


::: tip 因为压缩和解压比较常用，因此，x-cmd 提供两个别名:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## 例子

将指定文件或文件夹压缩为指定格式的压缩包

```sh
x z <file name>.<Compression format> <file or folder>
```

将指定压缩文件解压到指定目录，默认为当前目录

```sh
x uz <Compressed file name> <Target directory>
```

解压指定文件，解压后并删除源文件

```sh
x uzr <Compressed file name>
```

列出 test.tar.gz 文件内部包含的文件

```sh
x zuz ls <Compressed file name>
```
![zuz meme image](https://imgs.xkcd.com/comics/tar.png)

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x zuz z](/mod/zuz/z.md) | 压缩文件 |
| [x zuz uz](/mod/zuz/uz.md) | 解压压缩文件 |
| [x zuz uzr](/mod/zuz/uzr.md) | 解压文件然后删除原始文件 |
| [x zuz ls](/mod/zuz/ls.md) | 列出压缩文件内部包含的文件 |
| [x zuz show](/mod/zuz/show.md) | 查看 zuz 支持的文件格式 |
