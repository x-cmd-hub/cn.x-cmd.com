---
url: /mod/pick.md
---
# x pick

在终端中创建基于选项的交互式选择列表


::: tip
zsh 环境有时需要通过 `___X_CMD_PICK_SHBIN_CODE` 指定加载函数命令
:::


## 例子

统计文件信息，并在终端中创建基于所统计内容的交互式选择列表

```sh
stat `ls | x pick`
```

列举 "$___X_CMD_ROOT_MOD" 文件目录下的内容，并在终端中创建基于所列举内容的交互式选择列表

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

在终端中创建基于所列举内容的交互式选择列表，且最多可以选择两项。使用[Tab]键选择或反选

```sh
ls | x pick --limit 2
```

在终端中创建基于所列举内容列，并以两列的方式呈现的交互式选择列表

```sh
ls | x pick --col 2
```

获取 ___X_CMD_PICK_DATA 变量里面的数据列表

```sh
___X_CMD_PICK_DATA="$(ls)"; x pick
```

## 使用

```sh
x pick
```