---
url: /mod/pb.md
---
# x pb

通用命令行剪贴板工具。支持 macOS (pbcopy/pbpaste)、

Windows (clip/powershell)、Linux (xclip/xsel/wl-copy) 和 Termux。

自动检测平台，SSH 会话中使用 OSC52 协议。


::: tip
支持的复制方式：macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## 例子

管道内容复制到剪贴板（默认 copy）

```sh
echo "hello" | x pb
```

复制参数文本到剪贴板

```sh
x pb c hello world
```

粘贴剪贴板内容

```sh
x pb p
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pb c](/mod/pb/c.md) | 将命令行输出内容复制到剪贴板中 |
| [x pb p](/mod/pb/p.md) | 将剪贴板中的内容粘贴到命令行 |
