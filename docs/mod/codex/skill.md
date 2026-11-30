---
url: /mod/codex/skill.md
---
# x codex skill

管理用户级 Codex 中的 skill 机制

## 例子

在全局用户环境中启用 anthropics 的 docx

```sh
x codex skill use anthropics/docx
```

在全局用户环境中停用 anthropics 的 docx

```sh
x codex skill unuse anthropics/docx
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | 显示指定 Skill 的索引信息 |
| [x codex skill ll](#x-codex-skill-ll) | 列出可添加的 skill 列表 |
| [x codex skill ls](#x-codex-skill-ls) | 列出已经激活的 skill 列表 |
| [x codex skill add](#x-codex-skill-add) | 添加 skill 到用户或项目中 |
| [x codex skill rm](#x-codex-skill-rm) | 删除用户或项目中的 skill |
| [x codex skill use](#x-codex-skill-use) | 在全局用户环境中启用指定的 Skill |
| [x codex skill unuse](#x-codex-skill-unuse) | 在全局用户环境中停用指定的 Skill |
| [x codex skill suggest](#x-codex-skill-suggest) | 根据当前项目的上下文文件，生成推荐的 skill 列表 |


### x codex skill info

显示指定 Skill 的索引信息


- **使用**:

```sh
x codex skill info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定 Skill 的 ID |


### x codex skill ll

列出可添加的 skill 列表


- **使用**:

```sh
x codex skill ll
```

### x codex skill ls

列出已经激活的 skill 列表


- **使用**:

```sh
x codex skill ls
```

### x codex skill add

添加 skill 到用户或项目中


- **使用**:

```sh
x codex skill add [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要添加的 skill ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--global`, `-g` | 在全局用户环境中添加 skill |


### x codex skill rm

删除用户或项目中的 skill


- **使用**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要删除的 skill ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--global`, `-g` | 在全局用户环境中删除 skill |


### x codex skill use

在全局用户环境中启用指定的 Skill


- **使用**:

```sh
x codex skill use <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | skill ID |


### x codex skill unuse

在全局用户环境中停用指定的 Skill


- **使用**:

```sh
x codex skill unuse <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | skill ID |


### x codex skill suggest

根据当前项目的上下文文件，生成推荐的 skill 列表


- **使用**:

```sh
x codex skill suggest
```