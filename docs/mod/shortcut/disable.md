---
url: /mod/shortcut/disable.md
---
# x shortcut disable

禁用短名

## 例子

禁用名称为 mac 的短名

```sh
x shortcut disable mac
```

在 darwin 系统下禁用 m 短名

```sh
x shortcut disable --platform darwin m
```

按名称字段禁用 m 短名

```sh
x shortcut disable --by word m
```

禁用所有 x-cmd 为 mac 的短名

```sh
x shortcut disable --by x-cmd mac
```

禁用所有指向 `ls -lah` 命令的短名

```sh
x shortcut disable --by cmd 'ls -lah'
```

禁用 openai 类别下的所有短名

```sh
x shortcut disable --by category openai
```

## 使用

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--platform` |  | 仅禁用指定平台的短名 |
| `--by` |  | 按指定字段批量禁用 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | 禁用并设置短名（如未找到则执行 set） |


### x shortcut disable --set

禁用并设置短名（如未找到则执行 set）


- **使用**:

```sh
x shortcut disable --set
```