---
url: /mod/uninstall/rm.md
---
# x uninstall rm

卸载指定包管理器安装的软件

## 例子

卸载 brew 安装的 bat

```sh
x uninstall rm brew bat
```

## 使用

```sh
x uninstall rm <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 包管理器<br>`brew` &#124; `apt` &#124; `dnf` &#124; `apk` &#124; `pacman` ... |
| `#2` | 软件名 |
