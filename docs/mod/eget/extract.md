---
url: /mod/eget/extract.md
---
# x eget extract

从本地压缩包中提取 binary

## 例子

解压到当前目录

```sh
x eget extract ./rg-14.1.0.tar.gz
```

解压到指定目录

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

按文件名 glob 提取某个文件

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

解压全部内容

```sh
x eget extract --all ./archive.tar.gz
```

## 使用

```sh
x eget extract
```