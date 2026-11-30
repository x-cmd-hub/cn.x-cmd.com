---
url: /mod/clawhub/skill.md
---
# x clawhub skill

技能管理（搜索/查看/发布/删除/转移）

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | 浏览最新技能列表 |
| [x clawhub skill search](#x-clawhub-skill-search) | 搜索 ClawHub 技能市场 |
| [x clawhub skill get](#x-clawhub-skill-get) | 查看技能详情 |
| [x clawhub skill versions](#x-clawhub-skill-versions) | 列出技能的所有版本 |
| [x clawhub skill version](#x-clawhub-skill-version) | 查看特定版本详情 |
| [x clawhub skill scan](#x-clawhub-skill-scan) | 获取技能安全扫描结果 |
| [x clawhub skill file](#x-clawhub-skill-file) | 获取技能中的某个文件内容 |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | 获取技能审核状态 |
| [x clawhub skill publish](#x-clawhub-skill-publish) | 发布技能包（需要登录） |
| [x clawhub skill delete](#x-clawhub-skill-delete) | 删除/恢复技能（需要登录） |
| [x clawhub skill rename](#x-clawhub-skill-rename) | 重命名技能 slug（需要登录） |
| [x clawhub skill merge](#x-clawhub-skill-merge) | 合并两个技能（需要登录） |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | 技能所有权转移管理（需要登录） |


### x clawhub skill explore

浏览最新技能列表


- **使用**:

```sh
x clawhub skill explore [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--limit`, `-n` | 返回数量（1-200，默认 25） |
| `--sort` | 排序方式（默认 newest） |
| `--cursor` | 分页游标 |
| `--non-suspicious-only` | 仅返回已审核的技能 |
| `--json` | 以 JSON 格式输出 |


### x clawhub skill search

搜索 ClawHub 技能市场


- **使用**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 搜索关键词 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--highlighted-only` | 仅返回高亮/推荐的技能 |
| `--non-suspicious-only` | 仅返回已审核的技能 |


### x clawhub skill get

查看技能详情


- **使用**:

```sh
x clawhub skill get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill versions

列出技能的所有版本


- **使用**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--limit`, `-n` | 每页数量 |
| `--cursor` | 分页游标 |


### x clawhub skill version

查看特定版本详情


- **使用**:

```sh
x clawhub skill version <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |
| `#2` | 版本号 |


### x clawhub skill scan

获取技能安全扫描结果


- **使用**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--version` | 指定版本号 |
| `--tag` | 指定标签 |


### x clawhub skill file

获取技能中的某个文件内容


- **使用**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--filepath` | 文件路径 |
| `--version` | 指定版本号 |
| `--tag` | 指定标签 |


### x clawhub skill moderate

获取技能审核状态


- **使用**:

```sh
x clawhub skill moderate <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill publish

发布技能包（需要登录）


- **使用**:

```sh
x clawhub skill publish [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--slug` | 技能 slug |
| `--version` | 版本号 |
| `--archive` | 压缩包文件路径 |


### x clawhub skill delete

删除/恢复技能（需要登录）


- **使用**:

```sh
x clawhub skill delete|undelete <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill rename

重命名技能 slug（需要登录）


- **使用**:

```sh
x clawhub skill rename <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 当前 slug |
| `#2` | 新 slug |


### x clawhub skill merge

合并两个技能（需要登录）


- **使用**:

```sh
x clawhub skill merge <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标技能 slug |
| `#2` | 源技能 slug |


### x clawhub skill transfer

技能所有权转移管理（需要登录）


- **例子**:

发起技能转移

```sh
x clawhub skill transfer init my-skill target-user
```

接受技能转移

```sh
x clawhub skill transfer accept my-skill
```

查看待接收的转移

```sh
x clawhub skill transfer incoming
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | 发起技能所有权转移 |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | 接收技能转移 |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | 拒绝技能转移 |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | 取消技能转移 |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | 查看待接收的转移列表 |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | 查看待发出的转移列表 |


### x clawhub skill transfer init

发起技能所有权转移


- **使用**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |
| `#2` | 目标用户名 |


### x clawhub skill transfer accept

接收技能转移


- **使用**:

```sh
x clawhub skill transfer accept <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill transfer reject

拒绝技能转移


- **使用**:

```sh
x clawhub skill transfer reject <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill transfer cancel

取消技能转移


- **使用**:

```sh
x clawhub skill transfer cancel <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill transfer incoming

查看待接收的转移列表


- **使用**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

查看待发出的转移列表


- **使用**:

```sh
x clawhub skill transfer outgoing
```