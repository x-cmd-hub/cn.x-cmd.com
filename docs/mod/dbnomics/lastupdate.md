---
url: /mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

列出最近更新的数据集和提供者

## 例子

示例: 列出最近更新

```sh
x dbnomics lastupdate
```

示例: 限制返回 50 个数据集

```sh
x dbnomics lastupdate --datasets-limit 50
```

## 使用

```sh
x dbnomics lastupdate [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--datasets-limit` | 返回数据集数量 (最大 100) |
| `--datasets-offset` | 跳过的数据集数量 |
| `--providers-limit` | 返回提供者数量 (最大 100) |
| `--providers-offset` | 跳过的提供者数量 |
