---
url: /mod/shortcut/enable.md
---
# x shortcut enable

启用短名

## 例子

启用名称为 mac 的短名

```sh
x shortcut enable mac
```

在 darwin 系统下启用 m 短名

```sh
x shortcut enable --platform darwin m
```

启用所有 x-cmd 为 mac 的短名

```sh
x shortcut enable --by x-cmd mac
```

启用 openai 类别下的所有短名

```sh
x shortcut enable --by category openai
```

## 使用

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--platform` |  | 仅启用指定平台的短名 |
| `--by` |  | 按指定字段批量启用 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | 启用并设置短名（如未找到则执行 set） |


### x shortcut enable --set

启用并设置短名（如未找到则执行 set）


- **使用**:

```sh
x shortcut enable --set
```