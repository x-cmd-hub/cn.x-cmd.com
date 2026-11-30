---
url: /mod/eget/lsasset.md
---
# x eget lsasset

打印 release 的 asset 列表为统一 JSON（不经选 asset 流程）


::: tip 与 `x eget download` 走同一条数据获取路径（API 失败自动 HTML fallback），但跳过 manifest 匹配和打分选 asset，直接吐出原始 release JSON。
适合：管道给 `jq` / `x-cmd` 工具链处理、调试 eget 实际看到哪些 asset、给上层脚本做自定义筛选。

与 `x eget html` 的区别：`html` 跳过 API 仅走 HTML 抓取（诊断用），`lsasset` 先试 API、失败再降级 —— 日常首选。

输出 shape 固定为 `{tag_name, assets:[{name, browser_download_url, size, digest}]}`，不因数据源（API vs HTML）变化。
:::


## 例子

列出最新 release 的所有 asset

```sh
x eget lsasset BurntSushi/ripgrep
```

列出指定 tag 的 asset

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

管道给 jq 提取文件名

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## 使用

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 指定 release 版本标签 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--pre-release` | 允许预发布版本（无 --tag 时生效） |
