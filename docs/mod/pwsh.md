---
url: /mod/pwsh.md
---
# x pwsh

在 WSL2 或 Git Bash 终端中调用 PowerShell，提供系统管理、进程管理、磁盘管理等一站式 Windows 管理能力

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | 进入 PowerShell 交互模式 |
| [x pwsh computer](#x-pwsh-computer) | 更改计算机状态 |
| [x pwsh disk](#x-pwsh-disk) | 磁盘管理 |
| [x pwsh ip](#x-pwsh-ip) | IP 地址管理 |
| [x pwsh log](#x-pwsh-log) | 系统日志管理 |
| [x pwsh perf](#x-pwsh-perf) | 性能管理 |
| [x pwsh part](#x-pwsh-part) | 磁盘分区管理 |
| [x pwsh path](#x-pwsh-path) | 系统路径管理 |
| [x pwsh ps](#x-pwsh-ps) | 系统进程管理 |
| [x pwsh service](#x-pwsh-service) | 系统后台服务管理 |
| [x pwsh kill](#x-pwsh-kill) | 停止一个或多个正在运行的进程 |
| [x pwsh lsof](#x-pwsh-lsof) | 获取计算机信息 |
| [x pwsh admin](#x-pwsh-admin) | 使用管理员身份 |
| [x pwsh setup](#x-pwsh-setup) | 将 x-cmd 注入 PowerShell 环境，只能在 Git Bash 环境中使用 |


### x pwsh --repl

进入 PowerShell 交互模式


- **使用**:

```sh
x pwsh --repl
```

### x pwsh computer

更改计算机状态


- **使用**:

```sh
x pwsh computer
```

### x pwsh disk

磁盘管理


- **使用**:

```sh
x pwsh disk
```

### x pwsh ip

IP 地址管理


- **使用**:

```sh
x pwsh ip [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-c`, `--csv` | 以 CSV 数据格式显示 IP 地址数据信息 |
| `-j`, `--json` | 以 JSON 数据格式显示 IP 地址数据信息 |
| `-l`, `--list` | 以列表形式显示 IP 地址数据信息 |


### x pwsh log

系统日志管理


- **使用**:

```sh
x pwsh log
```

### x pwsh perf

性能管理


- **使用**:

```sh
x pwsh perf
```

### x pwsh part

磁盘分区管理


- **使用**:

```sh
x pwsh part
```

### x pwsh path

系统路径管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | 导入 WSL2 子系统路径信息 |
| [x pwsh path ls](#x-pwsh-path-ls) | 列举系统路径信息 |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | 获取 Git Bash 的 bash.exe 路径 |


### x pwsh path import

导入 WSL2 子系统路径信息


- **使用**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

列举系统路径信息


- **使用**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

获取 Git Bash 的 bash.exe 路径


- **使用**:

```sh
x pwsh path gitbash [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--unix` | 以 Unix 样式输出路径 |
| `--windows` | 以 Windows 样式输出路径（默认） |


### x pwsh ps

系统进程管理


- **使用**:

```sh
x pwsh ps
```

### x pwsh service

系统后台服务管理


- **使用**:

```sh
x pwsh service
```

### x pwsh kill

停止一个或多个正在运行的进程


- **使用**:

```sh
x pwsh kill
```

### x pwsh lsof

获取计算机信息


- **使用**:

```sh
x pwsh lsof
```

### x pwsh admin

使用管理员身份


- **使用**:

```sh
x pwsh admin
```

### x pwsh setup

将 x-cmd 注入 PowerShell 环境，只能在 Git Bash 环境中使用


- **使用**:

```sh
x pwsh setup|--setup
```