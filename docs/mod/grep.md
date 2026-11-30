---
url: /mod/grep.md
---
# x grep

grep (global regular expression) 是一个强大的文本搜索工具，用于从文件或标准输入中搜索符合特定模式的行。

该模块借助 fzf 为 grep 提供一款交互式 app，实时查看命令运行结果。

## 例子

示例: 启动交互式 APP 搜索当前目录

```sh
x grep
```

示例: 使用 fzf 交互式搜索

```sh
x grep --fz
```

示例: 从管道接收数据并交互式搜索

```sh
x ascii | x grep
```

示例: 搜索指定目录

```sh
x grep --fzfapp ~/.x-cmd.root
```

示例: 直接运行 grep 命令

```sh
x grep --cmd "pattern" file.txt
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x grep --fz](/mod/grep/--fz.md) | 使用 fzf 为 grep 提供交互式 APP |
| [x grep --cmd](/mod/grep/--cmd.md) | 直接运行 grep 命令 |
