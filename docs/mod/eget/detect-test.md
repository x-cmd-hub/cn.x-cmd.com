---
url: /mod/eget/detect-test.md
---
# x eget detect-test

用 scoring 算法跑 detect（verbose 输出每个 asset 分数），不下载

## 例子

看 ripgrep 在当前系统的 detect 评分

```sh
x eget detect-test burntsushi/ripgrep
```

看 linux/amd64 下 cli/cli 的评分

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## 使用

```sh
x eget detect-test [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-s`, `--system` |  | 目标平台（默认当前系统） |
| `-t`, `--tag` |  | 指定 release 版本标签 |
