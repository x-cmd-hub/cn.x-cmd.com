---
url: /mod/install/--search.md
---
# x install --search

[实验性功能] 从多个软件源和 skill 平台聚合搜索软件和 skill

## 例子

从所有来源搜索匹配 "ppt" 的软件和 skill

```sh
x install --search ppt
```

仅从软件源中搜索 PDF 相关软件

```sh
x install --search --package pdf
```

仅从 skill 平台中搜索 PPT 相关 skill

```sh
x install --search --skill ppt
```

搜索并以 JSON 格式输出结果

```sh
x install --search --json ppt
```

## 使用

```sh
x install --search [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 搜索关键词 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--package` | 仅从软件源中搜索（apt、brew、pixi、npm 等） |
| `--skill` | 仅从 skill 平台中搜索（skills.sh、clawhub.ai 等） |
| `--json` | 以 JSON 格式输出（供 AI Agent 使用） |
| `--tsv` | 以 TSV 格式输出 |
| `--csv` | 以 CSV 格式输出 |
