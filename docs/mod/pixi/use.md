---
url: /mod/pixi/use.md
---
# x pixi use

管理用户环境中的软件包. 默认等同于 `x pixi use add <pkg> [pkg...]` `pixi global install <pkg> [pkg...]`

## 例子

在用户环境安装 jq，等同于 `pixi global install jq`

```sh
x pixi use jq
```

在用户环境中安装 fish 和 jq，等同于 `pixi global install fish jq`

```sh
x pixi use fish jq
```

在用户环境中卸载软件包，等同于 `pixi global uninstall`

```sh
x pixi use rm jq
```

## 使用

```sh
x pixi use [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包名 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | 在用户环境安装软件包, 等同于 `pixi global install` |
| [x pixi use ls](#x-pixi-use-ls) | 列出在用户环境安装的软件包, 等同于 `pixi global ls` |
| [x pixi use rm](#x-pixi-use-rm) | 在用户环境中卸载软件包，等同于 `pixi global uninstall` |


### x pixi use add

在用户环境安装软件包, 等同于 `pixi global install`


- **使用**:

```sh
x pixi use add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包名 |


### x pixi use ls

列出在用户环境安装的软件包, 等同于 `pixi global ls`


- **使用**:

```sh
x pixi use ls
```

### x pixi use rm

在用户环境中卸载软件包，等同于 `pixi global uninstall`


- **使用**:

```sh
x pixi use rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包名 |
