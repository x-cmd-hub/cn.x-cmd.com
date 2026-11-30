---
url: /mod/sudo.md
---
# x sudo

封装 sudo/doas/su，在提升权限执行命令的同时，保持用户的 PATH 和环境变量

在特权进程中可用。


::: tip 回退顺序：优先 sudo，不可用则尝试 doas，最后回退到 su。
当 sudo 认证失败时，会提示是否切换到 su 方式。
:::

::: tip su 与 sudo 的区别：su 通过 `su <user> -s /bin/sh <script>` 执行，
需要 root 密码（而非当前用户密码），且默认切到 root。

使用 --suuser 指定用户；不指定时默认 root。
:::

::: tip 为什么用 x sudo 而非裸 sudo：例如你用 `x env use jq` 安装了 jq 到 HOME 下，
`sudo jq` 会因 PATH 被重置而报 "command not found"。x sudo 保持 PATH，

`x sudo jq` 正常执行。任何装在 HOME 下的软件（node、python 等）同理。
:::


## 例子

以 root 权限编辑系统 hosts 文件

```sh
x sudo vim /etc/hosts
```

更新软件包索引（自动选择 sudo/doas/su）

```sh
x sudo apt update
```

使用 su 以指定用户身份运行

```sh
x sudo --suuser admin whoami
```

以 sudo 执行 x-cmd 命令（保持 PATH）

```sh
x sudo hostname set myhost
```

## 使用

```sh
x sudo <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 要以提升权限运行的命令和参数 |
