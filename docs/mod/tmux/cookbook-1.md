---
url: /mod/tmux/cookbook-1.md
---

# tmux 配置难、难使用？`x tmux` 降低上手与使用成本

![x tmux](/image/mod/tmux.1_1.webp)

聊 tmux，常挂在嘴边的卖点是远程不断线、一屏多窗格 —— 听起来很香。可你真要上手时，面对的往往是另一套叙事：prefix 是啥、session 和 window 谁包谁、`.tmux.conf` 从哪抄起。文档和帖子一篇接一篇，核心动作却散在各处，热情容易先凉一半。

我们做 `tmux` 模块的初心很简单：**消除使用 tmux 门槛** —— 别先把自己逼成「配置专家」，再谈用得顺手。tmux 值得长期用，但入门不该从「拼完半页配置」开始。

`x tmux` **先把能日常能干活那一层配置铺好**：颜色、鼠标交互、滚动、右键菜单、复制、状态栏这些琐碎但是必要的需求，替你打一版底；你先用起来，真有其他喜好再慢慢往深处挖。这不是重写 tmux，而是快速使用 tmux 的捷径。

## 使用指南

::::ol
:::li 初始化配置
终端执行 **`x tmux --setup`**，然后重启或新开 tmux，让配置生效。
:::

:::li 快速进入/创建会话
执行 **`x tmux :会话名`**（如 **`x tmux :asd`**）。
:::

:::li 日常操作
在 tmux 内用鼠标切换窗格、拖分割；需要**弹出菜单**选动作时，先按 <kbd>Control</kbd> + <kbd>b</kbd>（prefix），**再按下** <kbd>b</kbd>
:::

:::li 查帮助与子命令
终端执行 **`x tmux --help`**，或查阅 x-cmd 模块说明，按需组合原生 tmux 参数。
:::
::::

::: tip
想快速试手感：先 **`x tmux --setup`**，再 **`x tmux :随便起个会话名`**，进去后先按 <kbd>Control</kbd> + <kbd>b</kbd>，**再按下** <kbd>b</kbd> **弹出菜单**。
:::

## tmux 模块解决的问题

::::ul
:::li 配置麻烦？只需运行下面一行命令
```sh
x tmux --setup
```

**手写或东拼西凑 `.tmux.conf`** 时，**少写一段，体验就容易掉档**；真正磨人的，往往是下面几块交互需求配置：

1. **显示**：真彩色/主题是否和本机终端对齐、状态栏怎么展示，否则一进去就发灰、信息看不清。
2. **鼠标与滚动**：能不能点选窗格、拖分割、滚轮跟不跟手；不配好就只能硬背快捷键。
3. **复制与系统剪贴板**：选中能否进剪贴板、和终端右键粘贴能否接上。
4. **右键菜单**：点选常用操作，分屏、新窗口、会话树，新建或关闭窗口、会话等；换机器、换终端、换 tmux 版本时，这几条经常要**重新摸索一遍**。

`x tmux --setup` 的作用，就是为你落一份 **最佳实践配置**：x-cmd 在源码目录维护这套配置，并把它接入 `~/.tmux.conf`（没有则新建）。上面列的几类问题，在这份配置里已经按常见用法写好默认值；你重启或新开 tmux 后即按该配置运行。若要个性化，再在 `~/.tmux.conf` 里追加或覆盖自己的片段即可。
:::

:::li 命令和快捷键记不住？常用操作先记这一组键就够

先按 <kbd>Control</kbd> + <kbd>b</kbd>（prefix），**再按下** <kbd>b</kbd>


会打开**弹出菜单**；拆分、新窗口、会话树等常用操作在里面选即可，不必先啃完整张快捷键表。
![x tmux popup](/image/mod/tmux.1_2.webp)
:::

:::li 总想不起来如何进入会话？只需记住 `x tmux :<会话名>`
以前要先判断会话在不在：
1. **会话不存在**时得 **`tmux new -s 会话名`**（或 `new-session`）
2. **会话已存在**时得 **`tmux attach -t 会话名`**
3. 中间还常夹杂 `tmux ls` 查看已有会话列表

现在， `x tmux :<会话名>`，例如：

```sh
# 进入 asd 会话，没有则创建一个名为 asd 的会话
x tmux :asd
```
![x tmux quick_session](/image/mod/tmux.1_3.webp)
:::

:::li 如何安装 tmux？交给 `x tmux`
`x tmux` 会自动检测本机有没有 tmux，没有就**按需下载**并直接启动
:::
::::

## FAQ

:::details `x tmux` 和直接装 tmux 有什么区别？ {open}
1. `x tmux` 的**上手层**，旨在让你**尽快拿到一个能用的 tmux**：默认里把鼠标、弹出菜单、剪贴板与滚轮、状态栏等**基本交互**先接顺
2. 同时提供会话捷径、别名和菜单，降低记忆成本。**真正跑起来的仍是系统里的 `tmux` 命令**，官方语法与子命令（如 `attach`、`ls`）你可以继续照文档用，没有被绑进另一套语法里。
:::

:::details 老用户已有自己的 `.tmux.conf` 怎么办？ {open}
可把 x-cmd 提供的内容当**打底**：在自有配置里该覆盖覆盖、该追加追加，与官方 tmux 不冲突。若想撤掉 x-cmd 对应配置的接入，可执行：

```sh
x tmux --clear
```

:::

:::details 复制、鼠标表现和文档不一致？ {open}
复制到剪贴板、滚轮、右键等行为依赖 **tmux 版本、终端和系统**，以你当前环境为准；setup 尽量统一常见场景，仍可能需要本地微调。
:::

:::details 如何在状态栏中添加符号或箭头？ {open}
1. 推荐使用 **`x font`** 模块安装 [Nerd Fonts](https://www.nerdfonts.com/) 字体，并在终端里把显示字体设为该字体，更多详情 => [font 模块](/mod/font.md)
2. 在 `~/.tmux.conf` 中 `# boot up x-cmd` <mark>之上</mark>添加如下配置（保存后重启或重载 tmux 配置生效）：

```txt{1-10}
___X_CMD_TMUX_RIGHT_ARROW_ICON=''
___X_CMD_TMUX_LEFT_ARROW_ICON=''
___X_CMD_TMUX_RIGHT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_LEFT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_SESSION_ICON='  '
___X_CMD_TMUX_UPLOAD_SPEED_ICON=''
___X_CMD_TMUX_DOWNLOAD_SPEED_ICON=''
___X_CMD_TMUX_TIME_ICON='  '
___X_CMD_TMUX_FOLDER_ICON=''
___X_CMD_TMUX_USER_ICON=' '

source-file '/.../x-cmd.tmux.conf' # boot up x-cmd
```
:::
