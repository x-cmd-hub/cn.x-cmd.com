---
url: /mod/is.md
---
# x is

值判断工具，用于检查值是否符合预期条件。

支持多值批量检查，所有检查通过才返回成功。


::: tip 最佳实践：
1. 批量检查多个值: 'x is int 1 2 3 4 5'
2. 检查变量未设置: 'x is unset VAR1 VAR2'
3. 检查文件最新: 'x is newest target src/* lib/*'
:::


## 例子

检查整数: 批量判断多值都是整数

```sh
x is int 42 100 -5 0
```

检查浮点数: 批量判断多值都是浮点数

```sh
x is float 3.14 -2.5 .5
```

检查正数: 批量判断多值都≥0

```sh
x is positive 1 10 100
```

检查负数: 批量判断多值都&lt;0

```sh
x is negative -1 -10 -100
```

范围检查: 批量判断多值都在[1,100]范围内

```sh
x is minmax 1 100 50 75
```

相等检查: 判断多值全相等

```sh
x is eq "a" "a" "a"
```

成员检查: 判断值在候选列表中

```sh
x is within "ok" pending success failed
```

分隔符列表: 逗号分隔列表成员检查

```sh
x is in "b" "a,b,c,d"
```

IP检查: 批量判断多值都是IPv4地址

```sh
x is ip 192.168.1.1 10.0.0.1
```

文件新旧: 判断文件比通配文件新

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

文件最旧: 判断文件比通配文件旧

```sh
x is oldest cache.txt /tmp/*.tmp
```

变量检查: 批量判断多变量都未设置

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

交互式检测: 判断是否为交互式会话

```sh
x is interactive && echo "Interactive" || echo "Script"
```

WSL检测: 判断是否在WSL环境中

```sh
x is wsl && echo "In WSL"
```

Termux检测: 判断是否在Termux环境中

```sh
x is termux && echo "In Termux"
```

环境 suitability: 判断是否适合启用advise功能

```sh
x is suitable_advise_env && x advise enable
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x is int](/mod/is/int.md) | 判断值是否为整数。支持多值批量检查，所有值都通过才返回0 |
| [x is float](/mod/is/float.md) | 判断值是否为浮点数（必须包含小数点）。支持批量检查 |
| [x is positive](/mod/is/positive.md) | 判断值是否为正整数（≥0）。支持多值批量检查 |
| [x is negative](/mod/is/negative.md) | 判断值是否为负整数（&lt;0）。支持多值批量检查 |
| [x is minmax](/mod/is/minmax.md) | 判断值是否在[min,max]范围内。格式: x is minmax MIN MAX VALUE... |
| [x is eq](/mod/is/eq.md) | 判断多值是否相等。不传参数时从stdin读取对比 |
| [x is within](/mod/is/within.md) | 判断第一个值是否在后面的候选列表中 |
| [x is in](/mod/is/in.md) | 判断值是否在分隔符列表中，默认为逗号。分隔符可用后缀指定: in- in_ in: in/ in&#124; 分别使用 - _ : / &#124; 。例: x is in a a,b,c |
| [x is ip](/mod/is/ip.md) | 判断值是否为IPv4地址。支持多值批量检查 |
| [x is newest](/mod/is/newest.md) | 判断第一个文件是否比其它文件新。支持通配符展开 |
| [x is oldest](/mod/is/oldest.md) | 判断第一个文件是否比其它文件旧。支持通配符展开 |
| [x is unset](/mod/is/unset.md) | 判断变量是否未设置。支持多变量批量检查 |
| [x is interactive](/mod/is/interactive.md) | 判断当前是否为交互式会话（检查PS1或$-包含i） |
| [x is interactive_tty](/mod/is/interactive_tty.md) | 判断stdin是否为交互式TTY（[ -t 0 ]） |
| [x is interactiveshell](/mod/is/interactiveshell.md) | 判断当前shell是否为交互式shell（检查$-包含i） |
| [x is repl](/mod/is/repl.md) | 判断当前是否处于REPL模式（检查$___X_CMD_REPL） |
| [x is stdout2tty](/mod/is/stdout2tty.md) | 判断stdout是否输出到TTY（[ -t 1 ]） |
| [x is wsl](/mod/is/wsl.md) | 判断当前是否在WSL环境中（检查uname -r和/proc/version） |
| [x is cygwin](/mod/is/cygwin.md) | 判断当前是否在Cygwin环境中（检查OSTYPE和uname -o） |
| [x is msys](/mod/is/msys.md) | 判断当前是否在MSYS/MinGW环境中 |
| [x is gitbash](/mod/is/gitbash.md) | 判断当前是否在Git Bash环境中（基于MSYS+Git特定变量） |
| [x is termux](/mod/is/termux.md) | 判断当前是否在Termux环境中（检查PREFIX和/data/data/com.termux） |
| [x is ish](/mod/is/ish.md) | 判断当前是否在iSH(iOS上的Alpine Linux)环境中 |
| [x is suitable_pkg](/mod/is/suitable_pkg.md) | 判断环境是否适合安装软件包（检查写权限和基本命令） |
| [x is suitable_advise_env](/mod/is/suitable_advise_env.md) | 判断环境是否适合使用advise功能（需要交互式+TTY+TERM） |
| [x is suitable_advise_repl](/mod/is/suitable_advise_repl.md) | 判断环境是否适合使用advise REPL功能 |
