---
url: /mod/eget/rate.md
---
# x eget rate

查看 GitHub API 速率限制


::: tip 目前只支持 GitHub —— api.github.com 提供 /rate_limit 端点返回剩余配额。
GitLab / Codeberg 只在每个 API 响应头里报告 rate limit，没有可独立查询的端点，因此暂不支持。

速率数据基于 EGET_GITHUB_TOKEN / GITHUB_TOKEN 鉴权。
:::


## 例子

查看 GitHub API 速率限制（剩余 / 上限 / 重置时间）

```sh
x eget rate
```

短名等价于默认 github

```sh
x eget rate gh
```

## 使用

```sh
x eget rate
```