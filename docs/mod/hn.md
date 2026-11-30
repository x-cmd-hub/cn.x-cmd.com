---
url: /mod/hn.md
---
# x hn

在命令行界面浏览 Hacker News，默认显示 top 帖子。可以通过 o 和 u 打开 HN 和 文章链接

## 例子

示例: 查看 HN top 热门帖子

```sh
x hn
```

示例: 查看 HN new 最新帖子

```sh
x hn new
```

示例: 查看 HN best 最佳帖子

```sh
x hn best
```

示例: 查看 HN ask 问答帖子

```sh
x hn ask
```

示例: 查看 HN show 展示帖子

```sh
x hn show
```

示例: 查看 HN job 招聘信息

```sh
x hn job
```

示例: 在 HN 网站搜索 nodejs 相关信息

```sh
x hn : nodejs
```

示例: 使用 AI 搜索 llama3 相关信息

```sh
x hn :: llama3
```

示例: 查看 ID 为 12345 的帖子内容

```sh
x hn item 12345
```

示例: 查看用户 dang 的信息

```sh
x hn user dang
```

示例: 计算用户 dang 的 h-index

```sh
x hn hi dang
```

示例: 以 JSON 格式查看 top 第 11-20 条

```sh
x hn top --json 11,20
```

示例: 以预览模式查看 best 帖子

```sh
x hn best --preview
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hn new](/mod/hn/new.md) | 显示 HN new 帖子 |
| [x hn top](/mod/hn/top.md) | 显示 HN top 帖子 |
| [x hn best](/mod/hn/best.md) | 显示 HN best 帖子 |
| [x hn ask](/mod/hn/ask.md) | 显示 HN ask 帖子 |
| [x hn show](/mod/hn/show.md) | 显示 HN show 帖子 |
| [x hn job](/mod/hn/job.md) | 显示 HN job 帖子 |
| [x hn item](/mod/hn/item.md) | 查看指定帖子的内容 |
| [x hn user](/mod/hn/user.md) | 查看用户数据信息 |
| [x hn hi](/mod/hn/hi.md) | 计算用户 hn-index |
| [x hn init](/mod/hn/init.md) | 使用交互模式初始化配置 |
| [x hn cfg](/mod/hn/cfg.md) | 配置管理，可管理数据存放时间，数据位置和代理等信息 |
| [x hn cur](/mod/hn/cur.md) | 当前会话默认值管理 |
| [x hn ddgo](/mod/hn/ddgo.md) | 使用 DuckDuckGo 在 Hacker News 网站搜索相关信息 |
| [x hn ddgoai](/mod/hn/ddgoai.md) | 使用 DuckDuckGo 和 AI，在 Hacker News 中搜索相关的信息 |
