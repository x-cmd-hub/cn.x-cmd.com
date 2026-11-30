---
url: /mod/os.md
---
# x os

查看操作系统信息，包括系统名称、架构、发行版、运行时间、

平均负载等。同时提供 hostname、cpu endianness、path 等相关模块的快捷方式。


::: tip name_、arch_、uname_、uptime_ 变体通过 x_ 变量返回值，用于高效脚本编写。
getname_、getarch_ 变体绕过缓存直接检测。
:::

::: tip 'x os is' 支持的参数：linux、darwin、win、wsl、termux、gitbash、sunos、
freebsd、openbsd、aix。其中 wsl 判断 WSL 环境（检测 WSL_INTEROP），

termux 判断 Termux 安卓终端环境，gitbash 判断 Git Bash 环境（检测 MSYSTEM），

其余与系统名称匹配（win 涵盖 CYGWIN/MSYS/MINGW/Windows）。
:::


## 例子

示例：显示当前操作系统名称

```sh
x os name
```

示例：显示当前系统架构

```sh
x os arch
```

测试：判断系统是否为 Linux（返回 0/1）

```sh
x os is linux
```

测试：判断是否运行在 WSL 环境中

```sh
x os is wsl
```

示例：显示系统运行时间

```sh
x os uptime
```

示例：显示系统平均负载

```sh
x os loadavg
```

示例：显示操作系统发行版信息

```sh
x os release
```

示例：显示短主机名（通过 hostname 模块）

```sh
x os hostname --short
```

示例：显示系统字节序（通过 cpu 模块）

```sh
x os endianness
```

示例：列出 PATH 变量（通过 path 模块）

```sh
x os path
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x os name](/mod/os/name.md) | 显示当前操作系统名称 |
| [x os name_](/mod/os/name_.md) | 通过 x_ 变量返回系统名称（带缓存，用于脚本） |
| [x os getname_](/mod/os/getname_.md) | 通过 x_ 变量返回系统名称（无缓存，直接检测） |
| [x os arch](/mod/os/arch.md) | 显示当前系统架构 |
| [x os arch_](/mod/os/arch_.md) | 通过 x_ 变量返回系统架构（带缓存，用于脚本） |
| [x os getarch_](/mod/os/getarch_.md) | 通过 x_ 变量返回系统架构（无缓存，直接检测） |
| [x os uname](/mod/os/uname.md) | 显示当前 uname 值 |
| [x os uname_](/mod/os/uname_.md) | 通过 x_ 变量返回 uname（带缓存，用于脚本） |
| [x os is](/mod/os/is.md) | 判断系统是否匹配指定类型，返回 0 或 1 |
| [x os lsname](/mod/os/lsname.md) | 列出所有支持的操作系统名称 |
| [x os lsarch](/mod/os/lsarch.md) | 列出所有支持的架构名称 |
| [x os lsuname](/mod/os/lsuname.md) | 列出所有支持的 uname 值 |
| [x os release](/mod/os/release.md) | 显示系统发行版详细信息 |
| [x os rname](/mod/os/rname.md) | 显示系统发行版名称 |
| [x os uptime](/mod/os/uptime.md) | 显示系统运行时间（秒） |
| [x os uptime_](/mod/os/uptime_.md) | 通过 x_ 变量返回系统运行时间秒数（带缓存，用于脚本） |
| [x os loadavg](/mod/os/loadavg.md) | 显示系统平均负载（1分钟、5分钟、15分钟） |
| [x os hostname](/mod/os/hostname.md) | 显示系统主机名（hostname 模块快捷方式） |
| [x os path](/mod/os/path.md) | 列出 PATH 环境变量（path 模块快捷方式） |
| [x os cpu](/mod/os/cpu.md) | 显示 CPU 信息（cpu 模块快捷方式） |
