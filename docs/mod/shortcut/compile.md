---
url: /mod/shortcut/compile.md
---
# x shortcut compile

将短名配置编译生成指定 Shell 的代码文件

## 例子

编译生成 bash 专用别名代码

```sh
x shortcut compile bash
```

编译生成 zsh 专用别名代码

```sh
x shortcut compile zsh
```

编译生成 fish 专用别名代码

```sh
x shortcut compile fish
```

编译生成 nu 专用别名代码

```sh
x shortcut compile nu
```

编译生成 xonsh 专用别名代码

```sh
x shortcut compile xonsh
```

编译生成 elvish 专用别名代码

```sh
x shortcut compile elvish
```

编译生成所有 Shell 的别名代码

```sh
x shortcut compile all
```

## 使用

```sh
x shortcut compile <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | Shell 名称或 'all'<br>`all` &#124; `bash` &#124; `zsh` &#124; `posixshell` &#124; `fish` ... |
