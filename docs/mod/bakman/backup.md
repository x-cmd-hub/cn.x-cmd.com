---
url: /mod/bakman/backup.md
---
# x bakman backup

创建带时间戳的文件备份

## 例子

示例: 备份单个文件

```sh
x bakman backup /path/to/config.json
```

示例: 批量备份多个配置文件

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## 使用

```sh
x bakman backup <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要备份的文件路径（支持多个） |
