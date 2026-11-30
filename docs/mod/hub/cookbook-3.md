---
url: /mod/hub/cookbook-3.md
---

# hub 私有化部署

hub 是 [x-cmd](https://x-cmd.com) 的云同步与分享服务。x-cmd 提供**私有化部署包**：把 x-hub 后端 + 前端部署到你自己的 Cloudflare 账号，数据完全在你的 Cloudflare 账号内（D1 / R2 / KV）。

::: info 私有化部署的优势
- **免费额度即可跑**：Cloudflare 免费版 + R2 免费额度（10GB 存储），个人与中小团队日常使用足够
- **数据在你自己账号里**：所有资源建在你的 CF 账号下，控制台里随时可见、可管理
:::

## 一、准备工作

::::ol
:::li 有一个 Cloudflare 账号
免费版即可。没有的话，到 [dash.cloudflare.com](https://dash.cloudflare.com) 注册 Cloudflare 账号。
:::

:::li 激活 R2 存储（一次性，约 1 分钟）
hub 的文件都存储在 R2 上，新账号要先激活一次，之后不用再管：

1. 登录 [dash.cloudflare.com](https://dash.cloudflare.com)，左侧导航点 **存储和数据库 → R2 对象存储**
2. 按页面提示确认激活。——**免费额度含 10GB 存储 + 每月 100 万次 A 类操作，个人使用完全足够**
:::
::::

## 二、快速开始

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip 想先审查脚本，或网络下载不畅？
到 [Releases](https://github.com/x-cmd-hub/x-hub/releases) 手动下载对应平台的包（`vX.Y.Z_<os>_<arch>.tar.gz`），解压后运行 `bash deploy.sh`，后续流程相同。
:::

## 三、部署后验证

```bash
# 后端健康检查（地址在部署完成时打印）
curl https://<worker-url>/ping
# 应返回 {"ping":"pong"}

# 前端：浏览器打开部署完成时打印的 Pages 地址
```

两项检查都通过，部署就完成了——后面的章节按需阅读即可。

## 无法打开浏览器登录？（容器 / 服务器）

正常部署会唤起浏览器完成cloudflare登录授权，容器 / 虚拟机 / 服务器里没有浏览器，改用 **API Token**。

::::ol
:::li 打开令牌管理页
登录 [dash.cloudflare.com](https://dash.cloudflare.com) → 左侧导航 **管理帐户 → 帐户 API 令牌** → 右上角 **创建令牌**。
:::

:::li 创建自定义令牌
跳过顶部的模板列表，往下翻到 **创建自定义令牌（Create Custom Token）→ 开始使用**，给令牌起个名字（如 `x-hub-deploy`）。
:::

:::li 设置权限
快速做法：权限选 **Read/Write all resources**（全量读写）。令牌是临时用的，部署完成后删除即可（见下方说明）。
:::

:::li 生成并使用 Token
创建令牌后复制 API Token（只显示这一次），然后在容器 / 虚拟机里：

```bash
export CLOUDFLARE_API_TOKEN=<你的token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details 高级用户：按最小权限逐条配置
不想给全量权限的话，在 Permissions 区块按下表逐条添加（最后一条仅在使用自定义域名时需要）：

| # | 作用范围 | 资源 | 操作 |
|---|---------|------|------|
| 1 | 帐户 | Workers Scripts | 编辑 |
| 2 | 帐户 | Workers KV Storage | 编辑 |
| 3 | 帐户 | Workers R2 Storage | 编辑 |
| 4 | 帐户 | D1 | 编辑 |
| 5 | 帐户 | Pages | 编辑 |
| 6（可选） | 区域 | Workers 路由 | 编辑 |

少任何一条，对应的部署步骤就会报权限错误（比如缺 D1 会建不了数据库）。
:::

::: warning
Token 泄漏等同于账号权限泄漏。用完可随时回到令牌管理页 Roll（轮换）或 Delete。
:::

## 四、自定义配置

部署前可编辑包内的 `deploy.conf`（改完重跑 `bash deploy.sh` 生效）：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `WORKER_NAME` | `hub` | 后端 Worker 服务名（小写字母/数字/连字符） |
| `SHARE_DOMAIN` | 空 | 托管在 Cloudflare 的根域；留空 = 部署时询问 |
| `PAGES_PROJECT` | 空 | 前端 Pages 项目名；留空 = 部署时询问（默认 `x-hub-web`） |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | 每用户月流量上限（1GB） |
| `R2_BUCKET` | `x-hub-files` | R2 桶名（同名自动复用已有桶） |
| `D1_NAME` | `x-hub-db` | D1 数据库名（同名自动复用已有库） |

### 关于域名（SHARE_DOMAIN）

**为什么要配置域名**：唯一影响的功能是**子域名分享**——配置后每个用户拥有 `用户名.你的域名` 形式的专属分享主页（如 `alice.example.com`）。这需要给 Worker 绑定 `*.域名` 的通配路由，只有托管在 Cloudflare 的自有域名才能做到，`workers.dev` 不支持。此外自有域名地址更干净（`api.域名` / `hub.域名`），且不依赖 `workers.dev` / `pages.dev` 这类公共域名（部分网络环境下访问受限）。

**没有域名会怎么样**：完全可用。后端跑在 `<worker>.workers.dev`，前端跑在 `<项目名>.pages.dev`，同步、文件、路径分享 `/s/:id` 等核心功能全部正常，仅子域名分享不可用。以后买了域名，托管到 Cloudflare 后改 `SHARE_DOMAIN` 重跑 `bash deploy.sh` 即可启用。

**有域名**：先把域名托管到 Cloudflare（控制台 Add a Site，按提示把注册商的 nameserver 改成 Cloudflare 分配的地址），再在 `SHARE_DOMAIN` 填根域，部署脚本会自动配置通配路由和子域地址。

## 五、升级

从 [Releases](https://github.com/x-cmd-hub/x-hub/releases) 下载新版包，解压后进入新目录重跑：

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # 检测到已部署的 Worker 后选「更新代码」即可，数据全保留
```

新目录没有旧配置没关系：脚本会自动找到你账号里的已有部署并复用全部资源。

## 六、常见问题

:::details 前端跨域（CORS）报错 {open}
检查部署目录 `wrangler.toml` 的 `ALLOWED_ORIGINS` 是否包含前端域名，缺了就补上后重跑 `bash deploy.sh`。
:::

:::details 邮件验证链接 404 {open}
执行 `grep FRONT_END_URL wrangler.toml` 检查，应为 `https://<pages-project>.pages.dev`（前端地址，不是 API 地址）；不对则改正后重跑 `bash deploy.sh`。
:::

:::details R2 报 10042 / enable R2 {open}
CF 账号还没激活 R2：控制台 → R2 对象存储 → 激活后重跑部署脚本。
:::

## 支持与反馈

- 问题反馈：[Issues](https://github.com/x-cmd-hub/x-hub/issues)
- 更多文档见部署包内 `deploy/docs/` 与 `docs/`
