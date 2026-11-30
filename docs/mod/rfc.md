---
url: /mod/rfc.md
---
# x rfc

RFC 文档覆盖了广泛的互联网协议、程序、过程和概念，是互联网标准和实践的主要文档集。

## 例子

管道默认输出 TSV,直接 grep/awk 处理

```sh
x rfc ls
```

输出 CSV,适合 Excel/pandas 导入

```sh
x rfc ls --csv
```

终端下用交互式 UI 浏览 RFC 文档

```sh
x rfc ls --app
```

查看 RFC 1003 文档内容

```sh
x rfc txt 1003
```

在 RFC 网站搜索 csv 相关内容

```sh
x rfc : csv
```

使用 AI 搜索并总结 HTTP 协议

```sh
x rfc :: http protocol
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x rfc ls](/mod/rfc/ls.md) | 列出 RFC 所有的文档 |
| [x rfc txt](/mod/rfc/txt.md) | 查阅 RFC 文档 |
| [x rfc ddgo](/mod/rfc/ddgo.md) | 在 RFC 网站中搜索指定内容 |
| [x rfc ddgoai](/mod/rfc/ddgoai.md) | 在 RFC 网站中搜索指定内容并使用 AI 总结 |
