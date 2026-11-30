---
url: /mod/mac/alias.md
---
# x mac alias

设置 `x mac` 命令的别名

## 例子

启用别名功能, 设为 mcli, 以后可以使用 mcli 代替 x mac

```sh
x mac alias enable mcli
```

启用别名功能, 不提供参数, 则默认为 m, 以后可以使用 m 代替 x mac

```sh
x mac alias enable
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | 查看当前 `x mac` 命令的别名状态 |
| [x mac alias enable](#x-mac-alias-enable) | 为 `x mac` 命令设置别名并启用设置的别名 |
| [x mac alias disable](#x-mac-alias-disable) | 禁用设置的别名 |


### x mac alias status

查看当前 `x mac` 命令的别名状态


- **使用**:

```sh
x mac alias status
```

### x mac alias enable

为 `x mac` 命令设置别名并启用设置的别名


- **使用**:

```sh
x mac alias enable <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 别名 |


### x mac alias disable

禁用设置的别名


- **使用**:

```sh
x mac alias disable
```