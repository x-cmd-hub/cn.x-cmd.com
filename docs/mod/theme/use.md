---
url: /mod/theme/use.md
---
# x theme use

全局使用命令行提示主题

## 例子

使用并设置 'robby' 作为命令行主题

```sh
x theme use robby
```

设置在 vscode 中使用 'robby' 命令行主题

```sh
x theme use --vscode robby
```

使用随机命令行主题当会话开启时

```sh
x theme use random
```

使用随机命令行主题并设置逗号分隔的随机范围 "ys,ya,vitesse"

```sh
x theme use random "ys,ya,vitesse"
```

## 使用

```sh
x theme use <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 主题名 |
