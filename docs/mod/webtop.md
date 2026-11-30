---
url: /mod/webtop.md
---
# x webtop

webtop 模块是基于 docker 命令为 linuxserver/webtop 镜像提供高级管理功能的封装模块，旨在简化用户使用和管理 linuxserver/webtop。

linuxserver/webtop 是一系列基于 linux 系统的 docker 镜像，由 linuxserver.io 社区构建和维护，能让用户通过浏览器流畅地使用容器的桌面环境。


::: tip
- 交互式环境默认设置了一个别名 alias xwt='x webtop'
- webtop 容器内的管理员用户名为 abc，使用 sudo 权限默认不需要输入密码
- 默认情况下，容器只允许来自 localhost 的用户访问，别的主机无法直接通过 `http://<IP>:<PORT>` 访问
- linuxserver.io/webtop 参考文档：https://docs.linuxserver.io/images/docker-webtop/
:::


## 例子

从 webtop 镜像中创建一个 ubuntu-kde 桌面系统容器

```sh
x webtop run ubuntu-kde
```

从 webtop 镜像中创建一个 arch-xfce 桌面系统容器

```sh
x webtop run arch-xfce
```

列出所有 webtop 容器

```sh
x webtop ps
```

用浏览器打开 webtop 容器的桌面环境

```sh
x webtop open
```

登录 x-webtop-40000 容器并打开 bash 会话

```sh
x webtop bash x-webtop-40000
```

停止 x-webtop-40000 容器

```sh
x webtop stop x-webtop-40000
```

删除 x-webtop-40000 容器映射的 HOME 目录

```sh
x webtop home rm x-webtop-40000
```

强制删除所有 webtop 容器

```sh
x webtop container rmfa
```

初始化 webtop 模块默认配置

```sh
x webtop init
```
# Webtop 模块介绍



Webtop 模块通过整合开源远程 Linux 桌面方案 Kasm 和 LinuxServer 提供的 `linuxserver/webtop` 容器镜像，极大地简化了 Webtop 的部署和使用。



该模块特别针对中日韩用户进行了优化，并提供了一些增强功能，提高用户体验。



## 设计场景


- 在本地轻松体验各种 Linux 发行版和桌面环境。
- 在容器化的桌面环境中使用浏览器作为主要工作工具。



## 限制及合理期待



因为最近批评声音比较多，所以先叠个甲，以防止用户对此有更高的期待。


1. 这是容器上安装的桌面系统，与在虚拟机/物理机上安装的 Linux 桌面发行版，一定会有很多区别。
2. 因为容器对宿主机安全的保护，因此 snap/flathub/appimage 都不能使用；但仍可以通过系统包管理器来安装一些桌面软件；另外，webtop 社区正在采用 proot-app 的方法来解决这个问题。我们在下面的正文会作一些基本介绍。
3. 安装的软件，也一定没有宿主机直接使用的用户体验好。不过，通过调高 stream quality 到 lossless，加上 kasm 在交互上的改进，已经非常接近原生应用的水平。



由于以上的限制，就我当前的工作流（高度依赖命令行）为例，webtop 实际上提供的价值是有限的，即使每个容器只占用了不到 750MB-1G的内存，而且待机时CPU占用率/耗电影响几乎为零。


1. 对于将容器作为开发环境的用户，webtop 类镜像将提供一种非命令行控制的备用方案；即使诸如 vscode 的 container 工作区已很好用的情况。
2. 有挂网页需求的用户；
3. 有些网页、本地应用构成一个相对独立的工作流程，此时用户可以在一个容器桌面来封装这个流程。平时不使用该流程时，可以直接 pause 这个容器。
4. 开发应用时，可直接在找开容器桌面的浏览器，以 localhost 方式调试。



如果用户还发现了一些有趣的玩法，欢迎到 github discussion、B站 或者 Youtube 账号下给我们留言分享。



## 主要功能


- **简化操作：** 通过 x-cmd 脚本库提供交互式 TUI 和命令补全功能，提升用户体验。
- **语言感知：** 根据环境变量, 自动在容器启动时设置语言
- **多种发行版和桌面环境：** 轻松体验不同的 Linux 发行版和桌面环境。
- **浏览器优先：** 针对容器桌面中以浏览器为主要工具的使用场景进行了优化。
- **镜像微调：** 可提供脚本调整基础镜像，减少每次的启动时间.



## 安全性



默认情况下，Webtop 模块仅允许来自 localhost 的访问，这意味着其他主机无法直接通过 `http://<IP>:<PORT>` 访问容器桌面。因此，为简化使用，默认不强制设置容器密码。



**如果需要限制其他用户的访问，请使用 `--password {password}` 选项设置密码。**



## 在容器中安装其他桌面软件



为了保护宿主机安全，Webtop 容器的权限受到一定限制，Flathub、Snap 和 AppImage 等应用管理器无法正常使用。



可以通过以下方式安装软件：


- **系统包管理器：** 使用系统自带的包管理器，例如 `apt install flameshot`。
- **proot-apps (实验性)：** LinuxServer 提供的 [proot-apps](https://github.com/linuxserver/proot-apps) 工具可安装更多桌面应用（如 `proot-apps install vscode`），但该方案占用空间较大，计划在未来改进并提供更完善的支持。





## 重要的 KASM 使用建议



以上内容有相关的演示实图，请查看本文开始的图片/视频演示。



### 提升画质



默认 `stream quality` 是 `medium`，但由于 webtop 直接在本地主机使用，因此可以不需要考虑带宽。建议调高至 `extream` 甚至 `lossless` ~



### 开启 audio


- kasm 支持高质量的音频同步
- 点开左侧的 kasm 的侧边设置栏，
- 此时屏幕上方的中间位置有三个图标，中间的图标开启声音，第三个图标则是开启话筒。



### （对于中日韩用户）输入法


- 最好的输入法配置往往是宿主环境的输入法
- 点开左侧的 kasm 的侧边设置栏，
- 找到 IME input mode，点击打开，此时，就可以在远程桌面上直接用宿主环境的输入法



### 使用 Chrome 浏览器的 PWA


- kasm 支持 PWA 特性，运用这个特性，可以获得接近系统原生桌面应用的用户体验。
- 当用户打开网页时，URL 栏上的右侧，会有一个图标，将鼠标移上去，会看到诸如 安装 `40000-ubuntu-kde` 之类的简介
- 点击安装这个 PWA 应用；以后这个应用就可直接打开该 container 的应用；
- 在 macOS上，当前的 `x webtop open` 会尝试先打开 PWA，如果失败了，才会以浏览器方式 -- 这种方式后面我们会逐渐推广到 Linux，windows 上。



### 除了 stop，还可以 pause


1. 部分容器不需要使用时，用户可以选择 stop 这个容器，以减少对cpu和内存的占用；注意关闭后 桌面中打开的网页、应用都会关闭
2. 另一种方式则是采用 pause，下次 unpause 时，打开的网页、应用依旧 ～
3. pause 将释放cpu占用，但估计不会对释放容器的内存占用；不过，近年 Linux 内存管理优来越来越强，至少不活跃的内存可以会转移到 swap 或者被压缩，所以用户可以边用边根据场景和硬件情况选择。



我个人因为开发工作切换频繁，有三个 webtop 容器忘记关闭了，不知不觉已在后台跑了两周。在这两周我并没有感觉到cpu、内存、用电、发热方面有异 -- 不过也不排除是我比较迟钝。



## 高阶: 管理容器的 HOME 目录



**TLDR:**



当你启动了名为 40000-ubuntu-kde 的容器时，


- `x webtop rm x-webtop-40000` 或者 `docker rm x-webtop-40000` 只会删除容器，但并**不会**移除容器中的 HOME 目录 (`/config`)，因为 webtop 模块会在启动时将创建一个宿主机的本地目录，将将其该目录映射为 `/config`。
- 在 `x webtop ps`，我们提供了 `x webtop home cd` 的交互选择
- 用户可以直接 [`x webtop home -h`](/mod/webtop/home.md) 了解更多的 home 管理功能；日后我们会提供诸如备份、克隆等功能。在此之前，用户直接把它按照正常文件夹管理即可 -- 备份，定制，克隆。



如果需要备份或克隆容器环境的 HOME 目录，需要了解我们的端口、容器名及 HOME 数据映射设计。详见下文。



### 端口和容器命名规则



**端口规则**:



Webtop 模块引入了一个惯例，每一类的系统-桌面都有一个固定的端口前缀：



例如：


- `400xx` —— ubuntu-kde
- `401xx` —— ubuntu-mate
- `410xx` —— debian-kde
- `411xx` —— debian-mate



假设用户同时启动的本地容器桌面最多不超过 10 个：


- 第一个 ubuntu-kde 容器的端口为 `40000`，第二个为 `40010`，以此类推。
- 第一个 debian-mate 容器 的端口为 `41100`，第二个为 `41110`。



我们为每个容器预留了九个可供映射的端口 ～



**容器命名** 为 `x-webtop-<PORT>`；打开的网页标签/PWA的默认命名则为 `<PORT>-<OS>-<DESKTOP>`；例如 `x-webtop-40000`， 对应的标签页名为 `40000-ubuntu-kde`。



因为用户一般都会集中在一种 OS-DESKTOP 组合，因此多使用两次，就会习惯记住。虽然这个设定牺牲了一定自由度，但也避免了每次创建和操作时想名字的麻烦。后面我们考虑以合适的方式加入标签的设计。





### HOME 目录持久化设计


- **默认映射：** 容器的 HOME 目录（`$HOME` 映射为 `/config`）自动映射到宿主机文件系统。
- **UID 和 GID 保持一致：** 容器用户的 UID 和 GID 与宿主机一致，确保文件权限匹配。



**重启不丢失 HOME 目录数据**



除非宿主机的 HOME 数据被显式删除，每次重启容器时，只要容器名相同，上次的 HOME 数据都会自动映射到新容器。这使得以下设置得以保留：


- 桌面配置（如壁纸和主题）
- 已安装的 x-cmd 和 proot-apps 软件



### 防冲突和混淆



同一系列的系统/桌面使用相同系列的端口和容器名，确保不同系统/桌面的配置数据不会混杂在一个 HOME 目录中。



### proot-apps 软件



proot-apps 是 LinuxServer 提供的 容器桌面软件管理器。



与 x-cmd 一样，都是将软件安装用户空间中，这样就不需要特权和修改全局依赖。下次只要加载同样的 HOME 目录，软件就会在。唯一的问题是，proot 的底层技术导致软件体积非常庞大。



该方案提供软件体积都比较大，我们正在积极探索和改进相关技术，并计划在未来提供更完善的支持。





## 其他问题



### 远程桌面关键用户体验



容器化桌面应用要获得良好体验，必须解决以下关键问题，而 Kasm 技术在某些方面表现出色：


1. 中文输入：本地中文输入法的支持至关重要。
2. 视频播放流畅度。
3. 音频播放功能。



问题 1：我是在十一假期期间偶然发现需要在设置中激活中文输入。



问题 3：我在 Kasm 版本中未找到音频播放的解决方案，但在 Webtop 镜像中却很容易启用。



### 为什么不采用 Kasm 镜像？


- 项目开发策略是先开发 Kasm 模块，再开发 Webtop 模块。
- Kasm 镜像的设计假设是面向远程服务器，因此默认需要配置证书、HTTPS 和密码。而 x-cmd 的应用场景更倾向于本地运行，例如测试、沙盒和开发环境。
- Webtop 提供的镜像更符合 x-cmd 的本地化应用理念。此外，Webtop 的作者也通过 proot-apps 尝试解决 Kasm 和 Webtop 都面临的桌面软件安装问题。
- Kasm 模块目前尚未在 x-cmd 的公开版本中发布，未来会以不同的定位进行开发和发布。



## 未来计划


- 容器启动时自动安装本地版本的 x-cmd。
- 增加 `clone` 和 `backup` 等子命令。
- 提供安全共享本地桌面的功能。
- 增加更多自定义选项。
- 优化 proot-apps 的空间占用。
- 支持生成 Docker Compose 文件。
- 提供 Webtop 服务器方案（可能）。



这个版本更加清晰地介绍了 Webtop 模块的功能、安全策略、软件安装方法以及未来计划，同时提供用户体验导向的实用建议。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop --init](/mod/webtop/--init.md) | 使用交互式表单初始化配置 |
| [x webtop --cfg](/mod/webtop/--cfg.md) | 配置管理 |
| [x webtop --cur](/mod/webtop/--cur.md) | 管理当前会话的 webtop 配置 |
| [x webtop ls](/mod/webtop/ls.md) | 列出 webtop 可用的镜像 |
| [x webtop open](/mod/webtop/open.md) | 用浏览器打开 webtop 容器桌面或查看相关资源网站 |
| [x webtop home](/mod/webtop/home.md) | 管理 webtop 容器映射的 HOME 目录 |
| [x webtop image](/mod/webtop/image.md) | 管理 webtop 镜像 |
| [x webtop container](/mod/webtop/container.md) | 管理 webtop 容器 |
| [x webtop run](/mod/webtop/run.md) | 从 webtop 镜像创建并运行新容器 |
| [x webtop ps](/mod/webtop/ps.md) | 列出所有 webtop 容器 |
| [x webtop stop](/mod/webtop/stop.md) | 停止 webtop 容器 |
| [x webtop restart](/mod/webtop/restart.md) | 重启 webtop 容器 |
| [x webtop start](/mod/webtop/start.md) | 启动已停止的 webtop 容器 |
| [x webtop rm](/mod/webtop/rm.md) | 删除 webtop 容器 |
| [x webtop pause](/mod/webtop/pause.md) | 暂停 webtop 容器内的所有进程 |
| [x webtop unpause](/mod/webtop/unpause.md) | 取消暂停 webtop 容器内的进程 |
| [x webtop bash](/mod/webtop/bash.md) | 登录 webtop 容器并打开 bash 会话 |
| [x webtop all](/mod/webtop/all.md) | 一键处理所有 webtop 容器 |
