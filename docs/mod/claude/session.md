---
url: /mod/claude/session.md
---
# x claude session

管理 Claude Code 的本地会话数据

## 例子

启动 FZF App，以交互方式浏览和管理本地会话（等同于 x claude sess fz）

```sh
x claude sess
```

以 TSV 格式列出所有项目下的会话

```sh
x claude sess ls -a -t
```

预演删除指定会话，仅显示将被移除的内容

```sh
x claude sess rm --dry-run <sessionId>
```

批量删除指定的本地会话

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

以简明易读的形式预览指定会话内容

```sh
x claude sess preview <sessionId>
```

提取指定会话内容到默认目录

```sh
x claude sess extract --session <sessionId>
```

提取指定会话内容到 ./out 目录

```sh
x claude sess extract --session <sessionId> --output ./out
```

导出当前项目的会话数据

```sh
x claude sess export
```

导出当前项目的会话数据到 backup.tar.gz 文件

```sh
x claude sess export -p . -o backup.tar.gz
```

导出当前项目的会话数据并上传到 hub

```sh
x claude sess export -o -
```

从 backup.tar.gz 导入会话数据到当前项目

```sh
x claude sess import backup.tar.gz
```

从 backup.tar.gz 导入会话数据到指定项目

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | 启动 FZF App，以交互方式浏览和管理本地会话 |
| [x claude session ls](#x-claude-session-ls) | 列出本地已保存的会话 |
| [x claude session rm](#x-claude-session-rm) | 删除指定的本地会话 |
| [x claude session cat](#x-claude-session-cat) | 输出指定会话的完整对话数据 |
| [x claude session preview](#x-claude-session-preview) | 以简明易读的形式预览指定会话内容 |
| [x claude session extract](#x-claude-session-extract) | 提取会话内容到结构化目录 |
| [x claude session export](#x-claude-session-export) | 导出项目的会话数据到备份文件 |
| [x claude session import](#x-claude-session-import) | 从备份文件导入会话数据到项目 |


### x claude session fz

启动 FZF App，以交互方式浏览和管理本地会话


- **使用**:

```sh
x claude session|sess fz
```

### x claude session ls

列出本地已保存的会话


- **使用**:

```sh
x claude session|sess ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--all`, `-a` | 列出所有项目下的会话 |
| `--project`, `-p` | 仅列出当前项目的会话 |
| `--csv`, `-c` | 以 CSV 格式输出结果 |
| `--tsv`, `-t` | 以 TSV 格式输出结果 |
| `--json`, `-j` | 以 JSON 格式输出结果 |


### x claude session rm

删除指定的本地会话


- **使用**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 会话 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--forced`, `-f` | 强制删除会话，不进行确认 |
| `--dry-run` | 仅显示将被删除的内容，不执行实际删除 |


### x claude session cat

输出指定会话的完整对话数据


- **使用**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 会话 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--full` | 输出完整对话内容 |
| `--part` | 仅输出第一次和最后一次对话 |
| `--csv`, `-c` | 以 CSV 格式输出结果 |
| `--tsv`, `-t` | 以 TSV 格式输出结果 |
| `--json`, `-j` | 以 JSON 格式输出结果 |


### x claude session preview

以简明易读的形式预览指定会话内容


- **使用**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 会话 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--full` | 预览完整对话内容 |
| `--part` | 仅预览第一次和最后一次对话 |


### x claude session extract

提取会话内容到结构化目录


- **使用**:

```sh
x claude session|sess extract [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--session` |  | 指定会话 ID |
| `--output` |  | 指定输出目录路径（可选） |


### x claude session export

导出项目的会话数据到备份文件


- **使用**:

```sh
x claude session|sess export [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-p`, `--project` |  | 指定要导出的项目路径 |
| `-o`, `--output` |  | 指定输出文件路径，使用 "-" 表示上传到 hub |


### x claude session import

从备份文件导入会话数据到项目


- **使用**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 备份文件路径 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-p`, `--project` |  | 指定要导入到的项目路径 |
| `-i`, `--input` |  | 指定输入备份文件路径 |
