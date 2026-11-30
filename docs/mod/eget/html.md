---
url: /mod/eget/html.md
---
# x eget html

通过 GitHub releases 页面 HTML 抓取 release 信息（API 限流时的降级路径）


::: tip 当 api.github.com 被限流（60 req/hr/IP 未认证配额耗尽）时，download / use / snap 路径会自动回退到这条 HTML 抓取路径。
`x eget html <repo>` 直接调用抓取器，不经 API —— 用来诊断「限流时 eget 实际看到什么」很方便。

等价于社区里常用的 `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download`，但按 GitHub releases 页面结构锚定了 owner/repo，避免误匹配。

输出与 API 路径同结构的 JSON（`{tag_name, assets[]}`），digest 留空、size 为 0 —— 因为 HTML 页面不提供这些字段。
:::


## 例子

抓取最新 release（不经 API）

```sh
x eget html ljh-sh/zhhz
```

抓取指定 tag 的 release

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## 使用

```sh
x eget html [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 指定 release 版本标签 |
