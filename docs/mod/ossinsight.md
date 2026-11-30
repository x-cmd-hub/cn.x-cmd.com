---
url: /mod/ossinsight.md
---
# x ossinsight

ossinsight 的 CLI


::: tip OSSInsight 提供 GitHub 开源项目的分析数据。
API 基础地址: https://api.ossinsight.io/v1
- 使用 `x ossinsight trend ls` 获取热门仓库
- 使用 `x ossinsight collection ls` 列出集合
- 使用 `x ossinsight stargazer ls <repo>` 获取关注者统计
:::


## 例子

列出所有 collections（默认交互表格）

```sh
x ossinsight collection ls
```

列出热门 collections

```sh
x ossinsight collection hot
```

获取 collection 仓库排名

```sh
x ossinsight collection ranking <id> --type stars
```

获取 collection 中的仓库列表

```sh
x ossinsight collection repos <id>
```

列出热门仓库（默认交互表格）

```sh
x ossinsight trend ls
```

按 7 天周期查看热门仓库

```sh
x ossinsight trend ls --period 7d
```

筛选 Python 热门仓库

```sh
x ossinsight trend ls --language python
```

获取仓库关注者列表

```sh
x ossinsight stargazer ls <owner/repo>
```

获取关注者国家分布

```sh
x ossinsight stargazer countries <owner/repo>
```

获取关注者历史趋势

```sh
x ossinsight stargazer history <owner/repo>
```

获取关注者组织分布

```sh
x ossinsight stargazer orgs <owner/repo>
```

获取 Issue 创建者列表

```sh
x ossinsight issue ls <owner/repo>
```

获取 Issue 创建者国家分布

```sh
x ossinsight issue countries <owner/repo>
```

获取 Issue 创建历史趋势

```sh
x ossinsight issue history <owner/repo>
```

获取 Issue 创建者组织分布

```sh
x ossinsight issue orgs <owner/repo>
```

获取 PR 创建者列表

```sh
x ossinsight pr ls <owner/repo>
```

获取 PR 创建者国家分布

```sh
x ossinsight pr countries <owner/repo>
```

获取 PR 创建历史趋势

```sh
x ossinsight pr history <owner/repo>
```

获取 PR 创建者组织分布

```sh
x ossinsight pr orgs <owner/repo>
```

查看当前配置

```sh
x ossinsight cfg ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ossinsight cfg](/mod/ossinsight/cfg.md) | 管理 ossinsight 模块配置 |
| [x ossinsight collection](/mod/ossinsight/collection.md) | 获取 collections 数据 |
| [x ossinsight trend](/mod/ossinsight/trend.md) | 获取热门仓库趋势 |
| [x ossinsight stargazer](/mod/ossinsight/stargazer.md) | 获取仓库关注者数据 |
| [x ossinsight issue](/mod/ossinsight/issue.md) | 获取仓库 Issue 创建者数据 |
| [x ossinsight pr](/mod/ossinsight/pr.md) | 获取仓库 PR 创建者数据 |
