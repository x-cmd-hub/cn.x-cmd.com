---
url: /mod/mac/sandbox.md
---
# x mac sandbox

沙盒, 对 macOS 的 sandbox-exec 进行封装; 用户现在可以采用 `-0|-1|-3|-5|-9` 进行基本权限的设置, 并增删权限.

## 例子

打开 claudecode，但禁止访问 "$HOME/.bitcoin"、 "$HOME/.ssh"、 "$HOME/Library"

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

规则集 9 默认允许所有权限。要阻止 curl 访问, 您需要指定 --no-net

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

规则集 0 默认拒绝所有权限。要运行像 /bin/echo 这样的命令，您需要指定 --init 并为文件 /bin/echo 执行权限

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

规则集 1 提供了访问系统 bin 文件夹和运行基本命令（如 echo）的默认权限

```sh
x mac sb -1 /bin/echo hi
```

规则集 3 提供了运行非交互式命令行工具（如 ls）的默认权限

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

规则集 3 提供了运行非交互式命令行工具（如 ls）的基本运行权限, 但用户仍需要对目录进行授权

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

规则集 5 提供了运行交互式 CLI 应用程序（如 bash）的默认权限

```sh
x mac sb -5 bash
```

规则集 5 提供了运行终端应用程序（如 `x-cmd ls`）的默认权限

```sh
x mac sb -5 x-cmd ls
```

拒绝写入 /tmp 目录。命令 `touch /tmp/test.txt` 应该失败。

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

允许读取特定文件 `/etc/hosts`。命令 `cat /etc/hosts` 应该成功。

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

拒绝所有对 `/tmp` 的文件系统访问。命令 `ls /tmp` 应该失败。

```sh
x mac sb -0 -d /tmp ls /tmp
```

## 使用

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | 允许访问指定的工作目录 |
| `--wf`, `--workfile` |  | 允许访问指定的工作文件 |
| `--trace` |  | 打印调试信息到指定文件 |
| `-c`, `--code` |  | 添加自定义沙盒规则代码 |
| `-q` |  | 快速添加沙盒规则代码（简写形式） |
| `-a` |  | 允许对文件或路径进行操作。格式：`[rwx]:路径`。`r`读, `w`写, `x`执行。`p`文件或子目录(默认)。例如：`r:/path/to/file` (读文件), `w:/path/to/dir` (写目录), `x:/bin/bash` (执行), `d:/tmp` (目录及子目录), `f:/etc/hosts` (特定文件) |
| `-d` |  | 拒绝对文件或路径进行操作。格式同 -a |
| `-F` |  | 拒绝访问指定路径的文件系统 (x-denyfs) |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--dryrun` | 仅打印生成的沙盒配置文件，不执行命令 |
| `--pp`, `--print-policy` | 打印生成的沙盒策略 |
| `-9` | 默认允许所有操作 (allow default), 用户可以减少权限以防止意外错误或保护隐私信息泄露; 用户可以借此采用黑名单的思路来构建安全沙盒 |
| `-1` | 使用规则集 1 (x-ruleset-1)，提供访问系统 bin 文件夹和运行基本命令的权限 |
| `-3` | 使用规则集 3 (x-ruleset-3)，提供运行非交互式命令行工具的权限 |
| `-5` | 使用规则集 5 (x-ruleset-5)，提供运行交互式 CLI 应用程序的权限 |
| `-8` | 使用规则集 8 (x-ruleset-8)，提供访问粘贴板的权限 |
| `--init` | 允许初始化操作 (x-init) |
| `--all` | 允许所有目录文件系统访问 (x-allow-rwx "/") |
| `--allrx` | 允许读与执行权限 (x-allow-allrx) |
| `--tty` | 允许 TTY 访问 (x-allow-tty) |
| `--no-tty` | 拒绝 TTY 访问 (x-deny-tty) |
| `--homebin` | 允许访问用户的 home bin 目录 |
| `--sysbin` | 允许访问系统 bin 目录 |
| `--home` | 允许访问用户的 home 目录 |
| `--no-home` | 禁止访问用户的 home 目录 |
| `--pwd` | 允许访问当前工作目录 |
| `--no-pwd` | 禁止访问当前工作目录 |
| `--ws` | 允许访问工作区目录 (最近的带有 .x-cmd 的目录) |
| `--no-ws` | 禁止访问工作区目录 (最近的带有 .x-cmd 的目录) |
| `--fork` | 允许 fork 进程 (x-allow-fork) |
| `--no-fork` | 拒绝 fork 进程 (x-deny-fork) |
| `--net` | 允许网络访问 (x-allow-net) |
| `--no-net` | 拒绝网络访问 (x-deny-net) |
| `--e` | 允许文件存在性检查 (x-allow-file-existence-check) |
| `--no-e` | 拒绝文件存在性检查 (x-deny-file-existence-check) |
| `--ioctl` | 允许 ioctl 操作 (x-allow-ioctl) |
| `--no-ioctl` | 拒绝 ioctl 操作 (x-deny-ioctl) |
| `--pb` | 允许粘贴板访问 (x-allow-pb) |
| `--no-pb` | 拒绝粘贴板访问 (x-deny-pb) |
| `--root` | 允许根目录文件系统访问 (x-allow-rwx "/") |
| `--no-root` | 拒绝根目录文件系统访问 (x-denyfs "/") |
