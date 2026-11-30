---
url: /mod/line/contain.md
---
# x line contain

检查文件或标准输入是否包含目标字符串，找到则返回 0。

## 例子

检查文件是否包含 "pattern"，如果存在则打印 "found"。

```sh
x line contain pattern /path/to/file && echo "found"
```

## 使用

```sh
x line contain
```