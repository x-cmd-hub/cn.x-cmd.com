---
url: /mod/eget/snap.md
---
# x eget snap

即下即运行，不安装到 PATH；类似 npx


::: tip
首次下载后缓存到本地，后续调用零网络开销。
:::

::: tip
--auto-check-update 1d：超过 1 天自动检查 GitHub Release 是否有新版本。间隔最小 5m；检查失败后同样至少等 5 分钟再重试。
:::


## 例子

直接运行 ripgrep

```sh
x eget snap BurntSushi/ripgrep --version
```

按扩展名搜索文件

```sh
x eget snap sharkdp/fd -e py -e js .
```

在 tmux 中运行 fzf

```sh
x eget snap junegunn/fzf --tmux
```

每天自动检查更新

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

运行指定版本

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

强制检查更新

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## 使用

```sh
x eget snap [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--auto-check-update` |  | 定期检查 GitHub Release 新版本（如 1d、1h、5m，最小 5m） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--update` | 强制检查更新，忽略缓存 |
| `-t`, `--tag` | 指定版本标签 |
| `-s`, `--system` | 指定目标平台（如 linux/amd64） |
| `-q`, `--quiet` | 静默模式 |
