---
url: /mod/pkg/ll.md
---
# x pkg ll

列出元数据中所有可用的包

## 例子

列出所有可用的包

```sh
x pkg ll
```

以 CSV 格式输出所有包

```sh
x pkg ll --csv
```

过滤匹配 'jq' 的包

```sh
x pkg ll --filter jq
```

## 使用

```sh
x pkg ll [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--csv` | 以 CSV 格式输出包列表 |
| `--filter` | 按关键字过滤包列表（模糊匹配） |
