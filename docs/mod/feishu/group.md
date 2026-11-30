---
url: /mod/feishu/group.md
---
# x feishu group

获取飞书群组列表、群信息、群成员

## 例子

列出飞书群组

```sh
x feishu group ls
```

获取指定群的信息

```sh
x feishu group info --chatid <chat_id>
```

以 JSON 格式列出群组

```sh
x feishu group ls --json
```

列出指定群的成员

```sh
x feishu group member ls --chatid <chat_id>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | 列出飞书群组 |
| [x feishu group info](#x-feishu-group-info) | 获取指定群的基本信息 |
| [x feishu group member](#x-feishu-group-member) | 列出指定群的成员 |


### x feishu group ls

列出飞书群组


- **例子**:

列出所有飞书群组

```sh
x feishu group ls
```

以 JSON 格式列出群组

```sh
x feishu group ls --json
```

按创建时间升序排列

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **使用**:

```sh
x feishu group ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--sort` &lt;type&gt; | 排序方式 |
| `--page` &lt;size&gt; | 每页数量 |
| `--json` | 以 JSON 格式输出 |


### x feishu group info

获取指定群的基本信息


- **例子**:

获取指定群的信息

```sh
x feishu group info --chatid <chat_id>
```

以 JSON 格式获取群信息

```sh
x feishu group info --chatid <chat_id> --json
```

- **使用**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 群 chat_id（可通过 `x feishu group ls` 获取） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出 |


### x feishu group member

列出指定群的成员


- **例子**:

列出指定群的成员

```sh
x feishu group member ls --chatid <chat_id>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | 列出指定群的成员 |


### x feishu group member ls

列出指定群的成员


- **例子**:

列出指定群 chat_id 的成员

```sh
x feishu group member ls --chatid <chat_id>
```

以 JSON 格式列出群成员

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **使用**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 群 chat_id（可通过 `x feishu group ls` 获取） |
| `--page` &lt;size&gt; |  | 每页数量（最大 100） |
| `--id-type` &lt;type&gt; |  | 成员 ID 类型（open_id / union_id / user_id，默认 open_id） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出 |
