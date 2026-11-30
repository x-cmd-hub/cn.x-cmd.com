---
url: /mod/str/slice.md
---
# x str slice

截取字符串片段（索引从 0 开始）。两种风格：
- slice: Python 风格，用冒号分隔起止位置（如 1:3、0:-1），负数索引从末尾计数
- substr: C 风格，参数为起始位置和长度（如 substr str 2 3）

## 使用

```sh
x str slice|substr
```