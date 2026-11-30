---
url: /mod.md
---
# `x <mod>`

> X-CMD 提供的功能模块，通过 `x <mod>` 的方式调用，更多介绍请查看 [get-started](/mod/get-started.md)

## 模块列表

### AI & Agent 🌟

- [x claw 🔥](/mod/claw.md): x-cmd AI 消息机器人
- [x agent 🔥](/mod/agent.md): x-cmd AI Agent 集成工具
- [x skill0 🔥](/mod/skill0.md): 通过方法论、数据/行为最佳约定，用于激发 LLM 潜力的种子 skill 集合及管理工具
- [x skill](/mod/skill.md): Skill 管理
- [x repo](/mod/repo.md): 代码仓库管理器（agent 共享）
- [x abox](/mod/abox.md): AI Agent Box - Docker 容器管理模块
- [x slash](/mod/slash.md): Agent Slash Command 管理器
- [x ask](/mod/ask.md): AI 问答助手
- [x gram](/mod/gram.md): 强制终止所有智能体进程，并在打包其记忆数据后清理原始文件
- [x whisper](/mod/whisper.md): 为 whisper.cpp 设计的增强模块
- [x claude](/mod/claude.md): 为 Claude Code 打造的命令行增强模块
- [x codex](/mod/codex.md): 为 Codex 打造的命令行增强模块
- [x openai](/mod/openai.md): 集成 OpenAI API，提供强大的 AI 能力，包括 ChatGPT 对话、文本生成、图片创作、语音转换等
- [x gemini](/mod/gemini.md): 使用 Gemini AI 模型
- [x deepseek](/mod/deepseek.md): 使用 DeepSeek AI 模型
- [x moonshot](/mod/moonshot.md): 使用  Moonshot 提供的 AI 服务, moonshot 的大模型叫 kimi
- [x kimi](/mod/kimi.md): 为 kimi-cli 打造的命令行增强模块
- [x zhipu](/mod/zhipu.md): 使用智谱 AI 模型
- [x doubao](/mod/doubao.md): 通过火山方舟平台，接入豆包大模型
- [x mistral](/mod/mistral.md): 使用 Mistral 提供的 AI 服务
- [x grok](/mod/grok.md): 使用 xAI grok 模型
- [x clawhub](/mod/clawhub.md): ClawHub 技能市场客户端
- [x openclaw](/mod/openclaw.md): 为 OpenClaw 打造的命令行增强模块
- [x crush](/mod/crush.md): 为 crush 打造的命令行增强模块
- [x aider](/mod/aider.md): 为 aider 打造的命令行增强模块
- [x lms](/mod/lms.md): LM Studio 命令行
- [x llmf](/mod/llmf.md): 基于 llamafile 零依赖运行本地大语言模型
- [x ollama](/mod/ollama.md): 本地部署大型语言模型的开源框架 ollama 的命令行客户端工具
- [x writer](/mod/writer.md): AI 文本处理模块
- [x jina](/mod/jina.md): 为 jina.ai 打造的命令行工具，提供获取网页内容、生成向量数据等等
- [x buse](/mod/buse.md): 为 browser-use 设计的增强模块
- [x openspec](/mod/openspec.md): openspec 命令增强
- [x speckit](/mod/speckit.md): 为 Spec Kit 设计的增强模块

### 基础库

- [x tailer](/mod/tailer.md): 消息队列监听
- [x service](/mod/service.md): 系统服务管理
- [x worker](/mod/worker.md): Worker 进程管理器
- [x sudo](/mod/sudo.md): 以提升权限执行命令，保持用户级 PATH 和环境变量
- [x os](/mod/os.md): 操作系统信息
- [x is](/mod/is.md): 判断值是否符合预期
- [x tmp](/mod/tmp.md): 临时文件和目录管理
- [x ccmd](/mod/ccmd.md): 命令结果缓存
- [x tee](/mod/tee.md): 重定向输出到文件和标准输出（保持 exit code）
- [x str](/mod/str.md): 字符串处理工具
- [x rand](/mod/rand.md): 随机数据生成器
- [x uuid](/mod/uuid.md): UUID 生成器
- [x assert](/mod/assert.md): 测试断言模块 - 验证预期行为
- [x date](/mod/date.md): 日期时间
- [x cron](/mod/cron.md): Cron 定时任务管理
- [x epoch](/mod/epoch.md): Unix 时间戳工具
- [x humantime](/mod/humantime.md): 人性化时间转换器
- [x timeout](/mod/timeout.md): 在时间限制内运行命令
- [x tmo](/mod/tmo.md): 超时执行命令
- [x sleep](/mod/sleep.md): 睡眠与定时任务
- [x fsiter](/mod/fsiter.md): 文件系统迭代与搜索工具
- [x seq](/mod/seq.md): 输出或处理数字序列
- [x cutt](/mod/cutt.md): 与 cut 类似, 用于从数据表输入中选择行列范围输出
- [x line](/mod/line.md): 行处理函数
- [x column](/mod/column.md): 表格对齐工具
- [x bakman](/mod/bakman.md): 备份管理器
- [x root](/mod/root.md): x-cmd 根目录管理
- [x shortcut](/mod/shortcut.md): 跨 Shell 别名管理器
- [x notify](/mod/notify.md): 发送系统通知

### 终端优化

- [x theme](/mod/theme.md): 更改终端命令行主题
- [x tmux](/mod/tmux.md): 增强型 tmux 命令
- [x advise](/mod/advise.md): 基于 advise jso 生成命令补全
- [x starship](/mod/starship.md): 为 starship 设计的增强模块
- [x ohmyposh](/mod/ohmyposh.md): 为 oh-my-posh 设计的增强模块
- [x font](/mod/font.md): 字体工具集
- [x cd](/mod/cd.md): 增强 cd 命令
- [x hotkey](/mod/hotkey.md): 管理快捷键绑定的功能部件
- [x colr](/mod/colr.md): 颜色查找器
- [x pick](/mod/pick.md): 终端中的交互式 GREP 工具
- [x cowsay](/mod/cowsay.md): ASCII 艺术图片模块

### 系统管理

- [x termux](/mod/termux.md): Termux Android 环境
- [x mac](/mod/mac.md): MacOS 实用功能
- [x ps](/mod/ps.md): 查看进程
- [x neo](/mod/neo.md): 显示带 ASCII 艺术 Logo 的系统信息（类 neofetch）
- [x top](/mod/top.md): 带交互式界面的进程查看器
- [x btop](/mod/btop.md): 系统资源监控器
- [x htop](/mod/htop.md): 为 htop 设计的增强模块
- [x id](/mod/id.md): 显示用户身份信息
- [x uname](/mod/uname.md): 显示系统信息
- [x sysctl](/mod/sysctl.md): 为 sysctl 设计的增强模块
- [x uptime](/mod/uptime.md): 显示系统运行时间和负载平均值
- [x kill](/mod/kill.md): kill 命令增强
- [x last](/mod/last.md): 显示用户登录历史
- [x pb](/mod/pb.md): 跨平台剪贴板工具

### 硬件

- [x hw](/mod/hw.md): 外设硬件聚合概览
- [x free](/mod/free.md): 显示内存使用情况
- [x cpu](/mod/cpu.md): CPU 信息、负载统计和检测
- [x gpu](/mod/gpu.md): GPU 信息、负载统计和显示器详情
- [x df](/mod/df.md): 显示磁盘空间使用情况
- [x smart](/mod/smart.md): smartctl 命令增强
- [x ncdu](/mod/ncdu.md): 为 ncdu 设计的增强模块
- [x disk](/mod/disk.md): 磁盘信息、文件系统使用率和分区列表
- [x wifi](/mod/wifi.md): WiFi 接口信息、网络扫描和连接管理
- [x usb](/mod/usb.md): USB 设备信息和列表
- [x display](/mod/display.md): 显示器信息和状态

### 文件/存储

- [x zuz](/mod/zuz.md): 压缩、解压文件，以及查看文件内容
- [x ls](/mod/ls.md): ls 命令增强
- [x ll](/mod/ll.md): 列表信息
- [x lsof](/mod/lsof.md): 为 lsof 设计的增强模块
- [x path](/mod/path.md): 处理 PATH 变量
- [x stat](/mod/stat.md): 显示文件或文件系统状态
- [x facl](/mod/facl.md): 获取文件访问控制列表 (ACL)

### 网络

- [x gg](/mod/gg.md): Google Gemini AI 搜索工具
- [x ping](/mod/ping.md): 为 ping 设计的增强模块
- [x tping](/mod/tping.md): Ping TCP 端口
- [x hi](/mod/hi.md): 输出 HTTP 信息
- [x ip](/mod/ip.md): 查询 ip 地址
- [x arp](/mod/arp.md): 获取 ARP 缓存表信息
- [x dns](/mod/dns.md): DNS 工具
- [x nets](/mod/nets.md): 为 netstat 设计的增强模块
- [x host](/mod/host.md): 基于 /etc/hosts 文件的 host 表管理
- [x hostname](/mod/hostname.md): 系统主机名管理
- [x route](/mod/route.md): 获取 ROUTE 表
- [x proxy](/mod/proxy.md): 用于设置代理的工具

### XaaS

- [x ossinsight](/mod/ossinsight.md): ossinsight 的 CLI
- [x umami](/mod/umami.md): umami 的 CLI
- [x mirror](/mod/mirror.md): 用于设置镜像源的工具
- [x hub](/mod/hub.md): 快速上传、加密托管并分享脚本
- [x ws](/mod/ws.md): workspace 管理工具

### 资讯

- [x tldr](/mod/tldr.md): 控制台命令的协作备忘单
- [x tlfz](/mod/tlfz.md): TLDR FZF - 使用 fzf 交互式浏览 TLDR
- [x man](/mod/man.md): 增强版 man 命令
- [x mankier](/mod/mankier.md): 搜索和浏览 ManKier 中的手册页
- [x cht](/mod/cht.md): 为开发者准备的速查表
- [x dbnomics](/mod/dbnomics.md): DBnomics 经济数据 API 客户端
- [x hn](/mod/hn.md): 在命令行交互表格界面浏览 Hacker News
- [x se](/mod/se.md): 搜索和浏览 Stack Exchange
- [x wkp](/mod/wkp.md): 用于搜索维基百科和获取文章摘要
- [x ddgo](/mod/ddgo.md): 互联网搜索引擎 DuckDuckGo 的 CLI 工具
- [x rfc](/mod/rfc.md): 为 RFC 文档设计的模块
- [x gtb](/mod/gtb.md): 搜索和浏览 Project Gutenberg 中的书籍.
- [x coin](/mod/coin.md): 加密货币行情查看器 (CoinPaprika 数据源)
- [x coincap](/mod/coincap.md): CoinCap 加密货币行情平台信息查看器
- [x ascii](/mod/ascii.md): 处理与 ASCII 相关的任务
- [x wttr](/mod/wttr.md): 查看天气
- [x emoji](/mod/emoji.md): 罗列 emoji
- [x hua](/mod/hua.md): 品读中华古诗文

### 日历

- [x ccal](/mod/ccal.md): 中国农历
- [x gcal](/mod/gcal.md): GNU gcal 的增强模块
- [x cal](/mod/cal.md): 采用格里历的 cal 命令

### 数据处理

- [x jq](/mod/jq.md): 为 jq 设计的增强模块
- [x yq](/mod/yq.md): 为 yq 设计的增强模块
- [x sed](/mod/sed.md): 为 sed 设计的增强模块
- [x sd](/mod/sd.md): 为 sd 设计的增强模块
- [x grep](/mod/grep.md): 带交互功能的模式搜索
- [x rg](/mod/rg.md): 为 rg 设计的增强模块
- [x find](/mod/find.md): 默认剪枝噪音目录的 find 封装，为 AI Agent 设计。通过控制隐藏目录，非隐藏目录，home目录噪音三个维度管理剪枝。
- [x bfind](/mod/bfind.md): 默认剪枝噪音目录的 BFS 封装，浅层优先，为 AI Agent 设计

### 包管理

- [x install](/mod/install.md): 跨平台安装器，支持软件、skill 等安装
- [x uninstall](/mod/uninstall.md): 软件卸载器
- [x env](/mod/env.md): 环境管理
- [x pkg](/mod/pkg.md): 包管理器
- [x eget](/mod/eget.md): 直连项目官仓取一手可运行二进制、新旧版本随取；新增裸名一键安装、免 sudo，为中国区内置托管加速
- [x cosmo](/mod/cosmo.md): 运行 cosmo 系列的应用程序
- [x asdf](/mod/asdf.md): 为增强 adsf 而设计的模块
- [x pixi](/mod/pixi.md): 为 pixi 设计的增强模块
- [x pkgx](/mod/pkgx.md): 为 pkgx 设计的增强模块
- [x apt](/mod/apt.md): apt 命令增强
- [x pacman](/mod/pacman.md): pacman 命令增强
- [x aur](/mod/aur.md): 搜索和浏览 AUR 中的应用
- [x paru](/mod/paru.md): paru 命令增强
- [x dnf](/mod/dnf.md): dnf 命令增强
- [x yum](/mod/yum.md): yum 命令增强
- [x brew](/mod/brew.md): Homebrew 包管理器封装
- [x apk](/mod/apk.md): apk 命令增强
- [x scoop](/mod/scoop.md): windows 的软件包管理工具
- [x choco](/mod/choco.md): 为开源软件而设计的第三方 Windows 包管理器
- [x winget](/mod/winget.md): 微软官方推出 windows 的软件包管理器

### 消息推送

- [x weixin](/mod/weixin.md): 微信机器人
- [x qywx](/mod/qywx.md): 使用 x qywx 发送、监听企业微信消息。
- [x discord](/mod/discord.md): 使用 Discord 群机器人发送消息
- [x telegram](/mod/telegram.md): 使用 Telegram 群机器人发送消息
- [x feishu](/mod/feishu.md): 使用 x feishu 发送、监听飞书消息。
- [x dingtalk](/mod/dingtalk.md): 使用钉钉群机器人发送消息

### 多媒体

- [x ffmpeg](/mod/ffmpeg.md): 转换、操作和流式传输多媒体
- [x gm](/mod/gm.md): 为 graphicsmagick 设计的增强模块
- [x pandoc](/mod/pandoc.md): 为 pandoc 设计的增强模块

### 安全与加密 🌟

- [x keyring](/mod/keyring.md): 加密本地 note — 把要复用的密钥 / 凭证 / 关键信息存到 OS 加密库,系统级保护,跨 session 取用
- [x cve](/mod/cve.md): CVE 命令行接口，由 x-cmd 驱动，通过 curl 从 x-cmd/cve 获取 CVE 索引。
- [x cwe](/mod/cwe.md): CWE 命令行接口，由 x-cmd 驱动，通过 curl 从 MITRE CWE 拉取数据。
- [x osv](/mod/osv.md): OSV（Open Source Vulnerabilities）项目的 CLI
- [x scorecard](/mod/scorecard.md): 为 OpenSSF scorecard 项目设计的模块
- [x shodan](/mod/shodan.md): Shodan 命令行接口由 x-cmd 驱动，主要使用 posix shell, awk 和 curl 来实现。
- [x kev](/mod/kev.md): KEV 清单（已知被利用的漏洞）
- [x hash](/mod/hash.md): 为文件或管道输入计算 MD5、SHA1、SHA256、SHA384 和 SHA512 校验和
- [x hashdir](/mod/hashdir.md): 计算目录的哈希值（遍历目录中所有文件）

### SSH

- [x ssh](/mod/ssh.md): 为 ssh 设计的增强模块
- [x cowrie](/mod/cowrie.md): 基于 docker 快速启动 cowrie
- [x endlessh](/mod/endlessh.md): 基于 Docker 快速启动 endlessh-go
- [x mosh](/mod/mosh.md): 为 mosh 设计的增强模块

### 云服务

- [x bwh](/mod/bwh.md): BandwagonHost VPS 管理器
- [x gddy](/mod/gddy.md): Godaddy website 命令行管理工具

### Git

- [x gh](/mod/gh.md): 在命令行管理 GitHub 工作
- [x gt](/mod/gt.md): 在命令行管理 Gitee 工作
- [x gl](/mod/gl.md): 在命令行管理 GitLab 工作
- [x tea](/mod/tea.md): 在命令行管理 gitea 工作
- [x cb](/mod/cb.md): Codeberg 轻量级 CLI
- [x fjo](/mod/fjo.md): 在命令行管理 forgejo 工作
- [x git](/mod/git.md): 为 git 设计的增强模块
- [x gitconfig](/mod/gitconfig.md): Git config 管理
- [x githook](/mod/githook.md): Git Hooks 管理

### 容器

- [x docker](/mod/docker.md): 增强型 docker 命令
- [x webtop](/mod/webtop.md): 为 linuxserver/webtop 设计的模块
- [x sb](/mod/sb.md): 在受限环境中安全运行命令，类似 Deno、Docker 的最小权限沙箱（sandbox）
- [x lsio](/mod/lsio.md): 用于查询 linuxserver.io 构建的 Docker 镜像

### Shell

- [x nu](/mod/nu.md): 为 nushell 设计的增强模块
- [x elv](/mod/elv.md): 为 elvish 设计的增强模块
- [x fish](/mod/fish.md): 为增强 fish Shell 设计的模块
- [x onsh](/mod/onsh.md): 为 xonsh 设计的增强模块
- [x tcsh](/mod/tcsh.md): 为 tcsh 设计的增强模块
- [x pwsh](/mod/pwsh.md): PowerShell 命令行管理工具 &lt;unstable&gt;

### 编辑器

- [x nano](/mod/nano.md): nano 命令的封装，自动按需安装和使用 GNU nano
- [x nanorc](/mod/nanorc.md): nano 语法高亮与配置

### 编程语言

- [x zig](/mod/zig.md): zig 命令增强
- [x lua](/mod/lua.md): lua 增强模块
- [x luarocks](/mod/luarocks.md): luarocks 的增强模块

### Python

- [x python](/mod/python.md): 增强型 python 命令
- [x pip](/mod/pip.md): 增强型 pip 命令

### JS

- [x node](/mod/node.md): 服务端 JavaScript 运行时
- [x npm](/mod/npm.md): Node 包管理器
- [x npx](/mod/npx.md): 从本地或远程 npm 包运行命令
- [x deno](/mod/deno.md): 一个现代化的 JavaScript 和 TypeScript 运行时
- [x bun](/mod/bun.md): 一个快速的多合一 JavaScript 运行时

### Perl & Raku

- [x perl](/mod/perl.md): 增强型 perl 命令
- [x raku](/mod/raku.md): 增强型 Raku 命令

### Java

- [x java](/mod/java.md): 增强型 java 命令
- [x groovy](/mod/groovy.md): 增强型 groovy 命令
