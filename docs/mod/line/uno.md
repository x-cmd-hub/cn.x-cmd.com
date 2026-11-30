---
url: /mod/line/uno.md
---
# x line uno

从标准输入中查找并打印只出现一次的行，保留第一次出现的顺序。

## 例子

处理两个数字列表和一个额外行，输出仅出现一次的行。

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

显示在 /bin 或 /usr/bin 中只出现一次的命令。

```sh
{ ls /bin /usr/bin; } | x line uno
```

## 使用

```sh
x line uno
```