---
url: /mod/shortcut/unset.md
---
# x shortcut unset

删除短名

## 例子

删除名称为 mac 的短名

```sh
x shortcut unset mac
```

删除 darwin 系统下的 m 短名

```sh
x shortcut unset --platform darwin m
```

删除所有 x-cmd 字段为 mac 的短名

```sh
x shortcut unset --by x-cmd mac
```

删除所有指向 `ls -lah` 命令的短名

```sh
x shortcut unset --by cmd 'ls -lah'
```

删除 openai 类别下的所有短名

```sh
x shortcut unset --by category openai
```

## 使用

```sh
x shortcut unset [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--platform` |  | 仅删除指定平台的短名配置 |
| `--by` |  | 按指定字段搜索删除 |
