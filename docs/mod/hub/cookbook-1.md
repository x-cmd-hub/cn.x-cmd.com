---
url: /mod/hub/cookbook-1.md
---

# 不用 U 盘、不用 Git，脚本上云，x me:script.sh 随时跑

在家里写了一半的脚本，到公司打开终端，直接跑 `x me:dev.sh` 就能继续。不用 U 盘、不用 Git、不用任何中间介质——只要那台机器能跑 x-cmd，你的脚本就在那儿等着。

这就是 `x hub` 带来的体验：脚本上云，一键运行。

## 快速上手

### 第一步：登录账号

```bash
x hub login
```

支持 GitHub 或微信登录，首次使用自动注册。

### 第二步：上传脚本

```bash
x hub file put example.sh me:example.sh
```

上传本地 `example.sh` 到云端，路径为 `me:example.sh`（`me:` 代指你的用户名）。

### 第三步：云端拉取并运行

```bash
x me:example.sh
```

x-cmd 会自动从云端拉取脚本到本地并执行，体验和直接运行本地脚本完全一样。

## 常见问题

### Q: 云端文件路径怎么理解？

`me:example.sh` 中 `me:` 是当前用户名的简写，等价于 `你的用户名:example.sh`。如果要给同事跑，需要把 `me` 换成实际用户名（如 `u-123456:example.sh`）。

### Q: 同事没有 x-cmd 怎么跑？

让他装 x-cmd，一条命令即可：

```bash
eval "$(curl https://get.x-cmd.com)"
```

装好后就能用 `x u-xxx:script.sh` 跑你分享的脚本了。

### Q: 私有文件和公开文件有什么区别？

默认上传是私有文件（只有自己能看到）。如果想分享给别人用，需要在上传时加 `--public`：

```bash
x hub file put --public example.sh me:example.sh
```

注意：即使设为公开，`x me:script.sh` 也只有你自己能跑。同事想跑你的脚本，仍然需要你把用户名告诉他。
