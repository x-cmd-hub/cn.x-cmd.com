# X-CMD

> X-CMD 是一个基于 POSIX shell 的工具库：333+ 模块、500+ 可移植包、1200+ 软件安装方案。

## 1. 安装与环境准备

### 安装

**快速安装（Linux/macOS/BSD/Windows WSL/GitBash，bash/zsh）：**
- curl: `eval "$(curl https://get.x-cmd.com)"`
- wget: `eval "$(wget -O- https://get.x-cmd.com)"`

**非 POSIX shell（Fish, Elvish, Nushell, xonsh, tcsh）：**
- Fish 文档：https://cn.x-cmd.com/start/fish.md
- Elvish 文档：https://cn.x-cmd.com/start/elvish.md
- Nushell 文档：https://cn.x-cmd.com/start/nushell.md
- xonsh 文档：https://cn.x-cmd.com/start/xonsh.md
- tcsh 文档：https://cn.x-cmd.com/start/tcsh.md

**系统包管理器：**
- Homebrew: `brew install x-cmd`，安装后运行 `x-cmd` 激活
- AUR: `sudo yay -S x-cmd`，安装后运行 `x-cmd` 激活

**Windows PowerShell：**
- PowerShell 文档：https://cn.x-cmd.com/start/powershell.md

**Docker 容器（无 curl/wget 的精简环境）：**
- 从宿主机：`x docker run -x -it <container>` 或 `x docker setup <container>`

**验证安装**：确认 `~/.x-cmd.root/X` 和 `~/.x-cmd.root/bin/x-cmd` 存在。
**更新**：`x upgrade` 或重新运行安装脚本。
**卸载**：`x uninstall self`

### 加载与 Fallback

1.  **加载**：在使用 `x` 命令前，先执行：
    ```sh
    [ -f ~/.x-cmd.root/X ] || eval "$(curl https://get.x-cmd.com)"
    . ~/.x-cmd.root/X
    ```
2.  **Fallback**：若 `x` 命令不可用（Shell 会话不持久），改用独立命令 `x-cmd <module> [args]`（位于 `~/.x-cmd.root/bin/x-cmd`，不依赖 Shell 函数加载）。
3.  **终极路径**：若 `x-cmd` 也未找到，使用绝对路径：`~/.x-cmd.root/bin/x-cmd <module> [args]`

## 2. AI 使用规则

- **工具可用性**：`x <tool>`（如 `x jq`、`x python`）会自动检测系统是否已安装该工具，缺失时静默安装可移植版本。适合确保工具可用的场景。
- **增强型模块**：部分模块提供增强功能，行为与原生命令不同（如 `x docker` ≠ `docker`，提供元数据提取和状态监控）。使用前运行 `x <module> --help` 确认。
- **结构化输出**：`x` 模块在管道模式下输出 TSV、JSON 或 `key: value` 格式，优先寻找 `--json` 标志。
- **无 TTY 约束**：不要在 AI 环境运行交互式 TUI APP 命令。

## 3. X-CMD 架构

### 模块类型

X-CMD 的功能以逻辑模块形式组织，分为两类：

1. **命令增强封装**：`x id`、`x uname`、`x df`、`x docker` 等，增强系统原生命令。
   - TTY 模式：交互式 TUI 或带颜色的结构化输出，便于人类阅读。
   - 管道模式：输出结构化数据（TSV 或 JSON），便于程序/AI 解析。
   - 注意：增强型模块（如 `x docker`）与原生命令行为不同，并非可直接替代。

2. **Shell 函数模块**：`x str`（字符串操作）、`x tldr`（文档浏览器）、`x ccal`（农历日历）等，提供原生不存在的功能。

### 智能检测（以 `x jq` 为例）

- 系统中已有 jq → 直接使用已安装的版本。
- 系统中没有 jq → 自动通过 `x snap jq` 按需下载可移植版本并运行。
- 对 AI 来说只需统一调用 `x jq`，无需关心工具是否预装。

### 包系统（`x env`）

X-CMD 管理一个可移植的包系统，支持静态/动态链接包，无需 root 权限，不影响系统环境。

三种使用模式：
- `x env use jq`：全局安装到用户环境，加载 x-cmd 后 `jq` 命令直接可用。
- `x env try jq`：临时安装，仅在当前 Shell 会话生效，退出后不保留。
- `x snap jq`：按需下载并直接运行，不修改环境变量。

其他命令：`x env ls`（查看已安装）、`x env ll`（查看全部可用包）、`x env unuse <pkg>`（卸载）、`x env gc`（回收空间）。

完整包列表：`x env ll` 或 https://cn.x-cmd.com/pkg.md

### 软件安装（`x install`）

不同系统的包管理器命名和用法各不相同（apt、dnf、brew、scoop 等），一些软件只能靠 `curl | sh` 安装。`x install` 将这些差异屏蔽在统一的别名后面：

- `x install docker`、`x install git` — 一条命令，自动适配当前系统的最佳安装路径。
- 收录 1200+ 常用软件的安装方式。

完整安装方式列表：`x install ll` 或 https://cn.x-cmd.com/install.md

## 4. 帮助系统

通过以下三级指令自主探索用法：
1. `x --help` — 查看所有可用模块。
2. `x <模块> --help` — 查看模块功能与子命令。
3. `x <模块> <子命令> --help` — 获取特定子命令的 TLDR 示例。

## 5. 常用模块速查

> 运行 `x <模块> --help` 获取详情。
> 全部模块列表：`x --help` 或 https://cn.x-cmd.com/mod.md
> 全部软件包列表：`x env ll` 或 https://cn.x-cmd.com/pkg.md

- **数据处理**：
  - `x jq`、`x yq` — JSON/YAML/TOML 处理。
  - `x csv` — CSV/TSV 数据的查询与转换。
  - `x str` — 字符串操作（Base64、URL 编解码、正则替换、随机字符串）。
  - `x sed`、`x sd`、`x grep`、`x rg` — 文本流处理与高性能搜索。
- **系统监控与网络**：
  - `x id`、`x df`、`x free`、`x ps`、`x stat`、`x hash` — 系统状态查看与文件指纹（管道模式输出结构化数据）。
  - `x ip`、`x dns`、`x ping`、`x curl`、`x ssh` — 网络诊断、地理位置与连接管理。
- **消息推送**：
  - `x feishu`、`x dingtalk`、`x telegram`、`x discord` — IM 机器人消息推送。
- **运行时环境**：
  - `x python`、`x node`、`x go`、`x bun`、`x java`、`x deno` — 运行时环境配置。
- **代码托管与容器**：
  - `x docker` — 增强型 Docker 管理（注意：行为与原生 `docker` 不同）。
  - `x gh`、`x gl`、`x git` — GitHub/GitLab CLI 封装。
- **云端脚本仓库（`x hub`）**：
  - `x hub login` — 登录/注册账户（AI 可直接运行此命令登录）。
  - `x hub file put/get/ls/cat` — 云端文件上传、下载、列表、查看。
  - `x hub file share <cloud_path>` — 为云端文件创建分享链接，支持 `--expires` 设置过期时间。
  - `x hub file share zip <cloud_zip_path>` — 将云端 zip 解压并生成多文件站点分享链接，可用于托管静态网页（zip 需包含 index.html），支持 `--entry` 指定入口文件。
  - `x hub file share ls` / `x hub file share rm` — 查看和删除分享链接。
  - `x hub cc` — 云端编译 Go/Zig/Rust 脚本。
  - `x hub rag ask/upload` — AI 知识库搜索与文档上传。
  - `x hub account/access/org` — 账户、访问控制与组织管理。
- **平台专用与辅助**：
  - `x mac` — macOS 系统信息与电池状态；`x termux` — Android 环境增强。
  - `x zuz` — 智能解压缩（自动识别格式）；`x gram`、`x writer` — AI 工作流编排。
  - `x tldr`、`x man`、`x cht` — 快速获取命令示例。

## 6. AI Skills

X-CMD 提供 200+ AI Skills 增强 Agent 的上下文感知：
- `x skill ll`：列出全量可用 Skills 或查看全部收录的 skills (https://cn.x-cmd.com/ai.md)。
- `x skill suggest`：根据当前目录推荐 Skills（适合项目初始化或工具选型时使用）。
- `x skill add <skill-id>`：激活指定 Skill。
- `x agent setup`：一键为当前 Agent 注入提示词和技能。

## 7. 错误恢复

- 若命令执行失败，先运行 `x <module> --help` 确认用法是否正确。
- 若模块未找到，运行 `x --help` 检索可用模块。
- 若包下载超时，重试一次或使用 `x install <pkg>` 尝试通过系统包管理器安装。

## 8. 参考

- 全部模块 (333+)：https://cn.x-cmd.com/mod.md（或 `x --help`）
- 全部软件包 (500+)：https://cn.x-cmd.com/pkg.md（或 `x env ll`）
- 收录的 AI Skills / MCP (140+)：https://cn.x-cmd.com/ai.md（或 `x skill ll`）
- 收录的软件安装方式 (1200+)：https://cn.x-cmd.com/install.md（或 `x install ll`）
- 本地文档：`x nihao --llmstxt`
