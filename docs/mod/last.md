---
url: /mod/last.md
---
# x last

增强版 `last` 命令，支持多种输出格式和过滤。

显示用户登录/注销记录、系统重启和会话时长。

支持 CSV、JSON、交互式 UI 和树形视图格式。



在 TTY 模式下，--all 和 --login 使用交互式选择器便于查看。

## 例子

交互式查看登录记录（TTY 默认）/ CSV 格式（管道）

```sh
x last
```

JSON 格式输出登录记录

```sh
x last --json
```

CSV 格式输出登录记录

```sh
x last --csv
```

仅显示系统重启记录

```sh
x last --reboot
```

树形视图显示登录记录（按重启分组）

```sh
x last --tree
```

仅显示用户登录记录（排除重启）

```sh
x last --login
```

## 使用

```sh
x last
```