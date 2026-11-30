---
url: /mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.cn.json" size="large" />

# x theme (2) - 提升终端体验

## 在命令行提示符上添加表情（emoji）

`x theme` 模块允许用户在命令行提示符上添加各种 `emoji`，让你的终端更具个性和趣味性。

例如，在当前会话的命令行提示符上加入点赞(👍)表情或显示中山当天的天气：

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/image/mod/theme.2_1.webp)

如果你希望为全局环境中的命令行提示符添加某些 `emoji`，可以使用类似以下命令：

```sh
x theme feature use emoji 👍
```

## 调整命令行提示符的符号（symbol）

`x theme` 模块提供了修改命令行提示符符号的功能。如果你对某些文化或符号感兴趣，想在提示符中展示特定的文化符号，可以尝试以下命令。

例如，尝试将当前会话命令行提示符的符号更改为道教文化的字符，或是埃及文化的字符：

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/image/mod/theme.2_2.webp)

## 使用 transient 功能

为了让用户在使用终端时能够更加专注于当前操作，避免被冗余的信息分散注意力，`x theme` 模块还提供了一个强大的功能 —— `transient`。

启用 transient 功能后，在每次命令执行时会自动清除旧的命令行提示符内容，减少无关信息的显示。

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/image/mod/theme.2_3.webp)

---
[更多] 如果想进一步了解 theme 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/theme
