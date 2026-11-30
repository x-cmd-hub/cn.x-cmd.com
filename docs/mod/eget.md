---
url: /mod/eget.md
---
# x eget

从 GitHub/GitLab/Codeberg Release 下载并安装预编译二进制文件（Inspired by zyedidia/eget）；`x eget use <name>` 一键安装到 ~/.local/bin，对知名项目支持裸名（如 `x eget use jq`），由 x install 数据库补全源作者仓库；支持通过 GHPROXY 加速 GitHub 下载；下载遇网速问题时，自动改走 x-cmd 的 eget 加速托管（保证中国区可用）。


::: tip
纯 shell 重新实现，100% 兼容 zyedidia/eget CLI（inactive）。MIT License。
:::

::: tip
推荐用法：`x eget use [owner/]<repo>` —— 从官方 Release 下载并安装到 ~/.local/bin（x-cmd 会自动把 ~/.local/bin 加入 PATH）。
:::

::: tip 裸名补全（如 `x eget use jq` → jqlang/jq）的数据来自 x install 数据库。
这个数据库只为方便把常用项目名映射到源作者仓库而存在，**不构成对项目本身的推荐或安全审查** —— 安装前请自行判断可信度。

详见 https://x-cmd.com/install，或 `x i` 交互查看。

如果你是项目作者，想让自己的项目进入数据库，可参考 https://x-cmd.com/install/submit。
:::

::: tip 多平台支持：GitHub、GitLab、Codeberg。短名 gh:/gl:/cb: 快速指定平台。
例如 x eget gl:owner/repo 从 GitLab 下载。暂不支持 Gitee（Release 下载需登录）。
:::

::: tip
x eget 直接从作者仓库下载，可按需获取所有版本。x pkg 是 x-cmd 官方打包维护的稳定发行渠道，只引入经过验证的稳定版本。
:::

::: tip
开发者按规范打包并发布到 Release，用户通过 x eget 即下即用，通过 x eget snap 即下即运行。
:::

::: tip 下载遇到网速问题时（中国区尤为常见），x-cmd 会自动改走 eget 加速托管来完成下载 —— 这是 x-cmd 的一个特色，
无需用户配置，任何网络环境下 `x eget` 都装得上。日志会写明切换原因（如 `stalled (connection too slow)`）；

不需要可用 `--no-mirror` 关闭。
:::

::: tip 不管是你自己的 ghproxy，还是上面的 eget 加速托管，都只作用于 asset 的下载；api.github.com 始终保持直连。
GitHub 下载默认带 SHA-256 校验，digest 直接从 api.github.com 取得、不经过任何托管 —— 因此校验值始终可信，

能用来验证托管下回来的 asset，保证下载的完整与安全。GitLab / Codeberg release API 无 digest 字段，这两条链路

静默跳过校验；可用 --no-verify 关闭。
:::

::: tip GitHub API 限流（60 req/hr/IP 未认证）的规避策略：先按 `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN` → `GH_TOKEN` → `gh auth token` 顺序找 token
（登录了 gh CLI 的用户无需额外配置，自动用 5000/hr 的认证额度）；如果实在没有 token、或者仍然被限流，就回退到抓 GitHub releases

页面 HTML（`expanded_assets/<tag>`）来取 asset 链接 —— 这条路径几乎不限流。日常使用很少会撞上限流。

CI / 合规场景如果不想 eget 隐式读取 `gh` 凭据，置 `EGET_NO_GH_AUTH_TOKEN=1` 即可关闭 `gh auth token` 自动查找，只用显式 env var。
:::

::: info 环境变量 `___X_CMD_GHPROXY_ENDPOINT`：GitHub 直连慢时走代理。仅作用于 github.com 资源下载，不影响 api.github.com 与其它 forge（gitlab / codeberg）。
支持两种写法，自动识别：
  - 前缀型：`___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - 替换型：`___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

末尾斜杠两种模式都会自动去掉。设置后 `x eget` / `x eget snap` 的下载链路均生效；下载日志会打印 `Using GHPROXY: ...` 提示。
:::


## 例子

安装到 ~/.local/bin（推荐用法）

```sh
x eget use fzf
```

移除 use 安装的 binary

```sh
x eget unuse fzf
```

即下即运行，不安装到 PATH（类似 npx）

```sh
x eget snap fzf -- --version
```

浏览 x install 收录的所有可 eget 安装的包（约 800+）

```sh
x eget ls
```

列出某仓库的所有 release 版本

```sh
x eget ls fzf
```

原始 eget — 下载默认 binary 到当前目录

```sh
x eget BurntSushi/ripgrep
```

原始 eget — 下载到指定目录

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

原始 eget — 下载指定版本

```sh
x eget --tag v2.42.1 cli/cli
```

原始 eget — 交叉下载其他平台

```sh
x eget --system linux/amd64 cli/cli
```

原始 eget — 通过 URL 下载

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

原始 eget — 使用短名从 GitLab 下载

```sh
x eget gl:owner/repo
```

从 pipe 读 release JSON，给每个 asset 打 fit 标签

```sh
< release.json x eget classify --tsv
```

把 asset JSON 直接喂给 classify，得到带 sha256/sig 的 fit 列表

```sh
x eget asset owner/repo --json | x eget classify --json
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x eget download](/mod/eget/download.md) | 下载并安装 binary —— 这是 x eget 的默认行为，可省略子命令直接 `x eget <repo>` |
| [x eget snap](/mod/eget/snap.md) | 即下即运行，不安装到 PATH；类似 npx |
| [x eget use](/mod/eget/use.md) | 安装 binary 到 ~/.local/bin |
| [x eget unuse](/mod/eget/unuse.md) | 移除 use 安装的 binary |
| [x eget usels](/mod/eget/usels.md) | 列出所有 use 安装的记录（owner/repo 与 binary 名），TSV 格式带表头 |
| [x eget upgrade](/mod/eget/upgrade.md) | 把 use 装的 binary 刷新到最新 release（默认走 snap cache，重复 use 是不会自动升级的） |
| [x eget which](/mod/eget/which.md) | 查找 snap 缓存的 binary 完整路径（不解压、不下载，仅返回已缓存版本） |
| [x eget ls](/mod/eget/ls.md) | 不带参数时，列出 x install 数据库中所有可用 eget 安装的包；带参数时，列出仓库的 release 版本或指定版本的 artifact |
| [x eget fit](/mod/eget/fit.md) | 按 platform/runtime slot 输出每个槽的最佳 asset（per-slot 路由） |
| [x eget assetfit](/mod/eget/assetfit.md) | per-asset 视角 —— 每个 asset 打一个 fit 标签（platform slot 或 runtime slot） |
| [x eget lsasset](/mod/eget/lsasset.md) | 打印 release 的 asset 列表为统一 JSON（不经选 asset 流程） |
| [x eget resolve](/mod/eget/resolve.md) | 解析匹配结果，不下载（显示选中的 artifact、URL、版本） |
| [x eget lsassetmap](/mod/eget/lsassetmap.md) | 输出 6 平台各自的最佳 candidate（独立诊断工具，不影响实际下载选择） |
| [x eget extract](/mod/eget/extract.md) | 从本地压缩包中提取 binary |
| [x eget cache](/mod/eget/cache.md) | 统一管理 eget 缓存（原始归档 + 抽取后的 snap binary） |
| [x eget rate](/mod/eget/rate.md) | 查看 GitHub API 速率限制 |
| [x eget html](/mod/eget/html.md) | 通过 GitHub releases 页面 HTML 抓取 release 信息（API 限流时的降级路径） |
| [x eget detect-test](/mod/eget/detect-test.md) | 用 scoring 算法跑 detect（verbose 输出每个 asset 分数），不下载 |
| [x eget detect-scoring2](/mod/eget/detect-scoring2.md) | 用 BISCORING（双向跨平台评分）算法跑 detect，不下载；只选为当前平台设计的 asset |
| [x eget detect-orig](/mod/eget/detect-orig.md) | 用 original 算法（zyedidia/eget 风格 tier matching）跑 detect，不下载 |
| [x eget parse](/mod/eget/parse.md) | 从 stdin 读 raw release JSON，吐出 per-asset 行（stdin-only 操作算子） |
| [x eget classify](/mod/eget/classify.md) | 从 stdin 读 release JSON，给每个 asset 打 fit 标签（stdin-only 操作算子） |
