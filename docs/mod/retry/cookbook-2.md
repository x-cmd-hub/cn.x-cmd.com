---
url: /mod/retry/cookbook-2.md
---

# x retry - 所支持的重试对象

因为二进制的 retry 命令只能重试外部命令, 没有办法重试在当前 shell 所定义的 shell 函数; `x retry` 模块的<u>设计初衷就是为解决 shell 函数的支持</u>.

但随着深入使用, 当前仍有一些情况需要支持, 这里

## 重试，采用 alias 所定义的命令

由于 alias 类似于宏, 需要在函数定义时展开, 因此其执行需要依赖 `eval` 函数.

例如, 我们定义一个 alias:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "some file exists."'
```

如果你直接使用 `x retry watch-some-file`, 则会碰到 `command not found`.

此时, 你可以使用 `x retry eval 'watch-some-file'`

一般来说, **alias 的行为在部分 posix shell 会有点复杂, 我们建议尽量使用函数**.

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "some file exists."; }
x retry watch_some_file
```

## 如何传入环境变量

例如, 待运行的命令需要传入环境变量

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**方法一**: 在 retry 前面传入环境变量

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

8*: 采用 `eval`

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

其实, 我们在考虑实现方法三:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

当前, 方法三没有实现; 因为我们没有找到必要的使用场景. 如果你遇到不适合方法一和方法二的场景, 请[告诉我们](https://x-cmd.com/start/community).

## 在 nushell ( 或者 fish, pwsh, elvish 等 ) 下重试 nushell ( 或者 fish, pwsh, elvish 等 ) 所定义的函数

当前不支持, 因为在非 posix shell 环境下, x-cmd 是以外部命令方式执行的. nushell 所定义的函数没有办法传递进去.

不过, 跟 `x cd` 一样, 我们后面会提供针对性的实现, 从而实现这个功能.

