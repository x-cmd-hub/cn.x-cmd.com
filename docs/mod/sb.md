---
url: /mod/sb.md
---
# x sb

`x sb` 是一个跨平台沙箱（sandbox）执行工具，用于以最小权限运行命令。

它支持类似 Deno 风格的权限控制，例如 --net 启用网络访问，--tty 允许 TTY 访问，--pwd 允许访问当前目录等。



在 macOS 上，它使用 `sandbox-exec` 创建临时 profile 文件进行隔离；

在 Linux 上，使用 pledge 机制模拟最小权限运行；

对于不支持的系统可使用 `___X_CMD_SB_RUN_ANYWAY=1` 强制执行。



适用于想在不使用 Docker 的情况下，对脚本或命令运行进行权限隔离的场景。

## 例子

阻止 curl 访问

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

允许对 "./tmp" 目录执行写操作。命令 `touch /tmp/test.txt` 应该成功

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

访问 Home 目录。命令 `ls ~` 应该成功

```sh
x sb --home ls ~
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x sb airrun](/mod/sb/airrun.md) | 提供广泛本地资源访问（如文件系统、TTY）的同时，禁止网络访问 |
| [x sb editrun](/mod/sb/editrun.md) | 允许对指定目录或文件执行修改的操作（如创建、写入、删除文件） |
| [x sb stdiorun](/mod/sb/stdiorun.md) | 提供高度受限的沙箱环境，禁止文件系统修改和网络访问 |
