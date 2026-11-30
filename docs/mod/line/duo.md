---
url: /mod/line/duo.md
---
# x line duo

从标准输入中查找并打印重复的行，保留第二次出现的顺序。支持 `-f 字段` 检查特定字段和 `-s 分隔符` 自定义字段分隔符。

## 例子

处理两个列表（1,2,3 和 5,4,3），打印重复行（3）的第二次出现。

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

显示在 /bin 和 /usr/bin 中出现两次及以上的命令。

```sh
{ ls /bin /usr/bin; } | x line duo
```

## 使用

```sh
x line duo
```