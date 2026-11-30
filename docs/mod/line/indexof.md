---
url: /mod/line/indexof.md
---
# x line indexof

查找第一个包含目标字符串的行号。


::: tip
脚本开发可用 `indexof_`（支持 `--awk`/`--sh` 模式）
:::


## 例子

从标准输入中查找 "hello" 的行号。

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

在文件中查找 "pattern" 的行号。

```sh
x line indexof pattern /path/to/file
```

## 使用

```sh
x line indexof
```