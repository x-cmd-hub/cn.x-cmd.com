---
url: /mod/dbnomics/provider.md
---
# x dbnomics provider

查询数据提供者

## 例子

示例: 列出所有数据提供者

```sh
x dbnomics provider
```

示例: 限制返回 20 个提供者

```sh
x dbnomics provider --limit 20
```

示例: 获取 ECB 提供者详情

```sh
x dbnomics provider ECB
```

## 使用

```sh
x dbnomics provider [FLAGS]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--limit` | 返回项目数量 |
| `--offset` | 跳过的项目数量 |
