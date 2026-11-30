---
url: /mod/bakman/clean.md
---
# x bakman clean

清理旧备份，保留指定数量的最新备份

## 例子

示例: 保留5个最新备份（默认）

```sh
x bakman clean /path/to/config.json
```

示例: 自定义保留10个最新备份

```sh
x bakman clean /path/to/config.json 10
```

## 使用

```sh
x bakman clean <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要清理备份的文件路径 |
| `#2` | 要保留的备份数量（默认：5） |
