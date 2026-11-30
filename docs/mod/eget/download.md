---
url: /mod/eget/download.md
---
# x eget download

下载并安装 binary —— 这是 x eget 的默认行为，可省略子命令直接 `x eget <repo>`

## 例子

下载默认 binary 到当前目录

```sh
x eget BurntSushi/ripgrep
```

下载到指定目录

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

下载指定版本

```sh
x eget --tag v2.42.1 cli/cli
```

交叉下载其他平台

```sh
x eget --system linux/amd64 cli/cli
```

仅下载到 tmp，不解压安装

```sh
x eget --download-only cli/cli
```

## 使用

```sh
x eget download [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--to` |  | 安装目录（默认当前目录） |
| `-t`, `--tag` |  | 指定版本标签 |
| `-s`, `--system` |  | 指定目标平台（如 linux/amd64、darwin/arm64） |
| `--speed-limit` |  | 速度兜底阈值（字节/秒），低于此速度持续 N 秒则断开走 mirror（默认 50000） |
| `--speed-time` |  | 持续低速多少秒后断开走 mirror（默认 5） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--download-only` | 仅下载压缩包到 tmp，不解压 |
| `--source` | 下载源码 tarball 而非预编译 binary |
| `--pre-release` | 允许预发布版本 |
| `--forge` | 指定 forge（github / gitlab / codeberg） |
| `-q`, `--quiet` | 静默模式 |
| `--no-verify` | 跳过 SHA-256 校验 |
| `--no-mirror` | 禁用 eget 加速托管，下载全程直连 |
