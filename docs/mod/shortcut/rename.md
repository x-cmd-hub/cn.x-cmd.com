---
url: /mod/shortcut/rename.md
---
# x shortcut rename

重命名短名

## 例子

将 m 重命名为 mcli

```sh
x shortcut rename m mcli
```

在 darwin 系统下将 m 重命名为 mcli

```sh
x shortcut rename --platform darwin m mcli
```

## 使用

```sh
x shortcut rename [OPTIONS] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 原短名 |
| `#2` | 新短名 |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--platform` |  | 仅重命名指定平台的短名 |
