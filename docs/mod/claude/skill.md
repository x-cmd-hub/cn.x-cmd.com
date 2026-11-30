---
url: /mod/claude/skill.md
---
# x claude skill

管理 Claude Skills

## 例子

列出可以添加的技能模板

```sh
x claude skill ll
```

列出用户和项目中的技能

```sh
x claude skill ls
```

在当前项目环境中添加 anthropics 的 docx skill

```sh
x claude skill add anthropics/docx
```

在全局用户环境中启用 anthropics 的 docx skill

```sh
x claude skill use anthropics/docx
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | 显示指定 Skill 的索引信息 |
| [x claude skill ll](#x-claude-skill-ll) | 列出可添加的 skill |
| [x claude skill ls](#x-claude-skill-ls) | 列出用户和项目中的 skill |
| [x claude skill add](#x-claude-skill-add) | 添加 skill 到用户或项目中 |
| [x claude skill rm](#x-claude-skill-rm) | 删除用户或项目中的 skill |
| [x claude skill use](#x-claude-skill-use) | 在全局用户环境中启用指定 skill，相当于 add --global |
| [x claude skill unuse](#x-claude-skill-unuse) | 在全局用户环境中停用指定的 skill，相当于 rm --global |
| [x claude skill suggest](#x-claude-skill-suggest) | 根据当前项目的上下文文件，生成推荐的 skill 列表 |


### x claude skill info

显示指定 Skill 的索引信息


- **使用**:

```sh
x claude skill info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定 Skill 的 ID |


### x claude skill ll

列出可添加的 skill


- **使用**:

```sh
x claude skill ll
```

### x claude skill ls

列出用户和项目中的 skill


- **使用**:

```sh
x claude skill ls
```

### x claude skill add

添加 skill 到用户或项目中


- **使用**:

```sh
x claude skill add [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要添加的 skill ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--global`, `-g` | 在全局用户环境中添加 skill |


### x claude skill rm

删除用户或项目中的 skill


- **使用**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要删除的 skill ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--global`, `-g` | 在全局用户环境中删除 skill |


### x claude skill use

在全局用户环境中启用指定 skill，相当于 add --global


- **使用**:

```sh
x claude skill use <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要添加的 skill ID |


### x claude skill unuse

在全局用户环境中停用指定的 skill，相当于 rm --global


- **使用**:

```sh
x claude skill unuse <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要删除的 skill ID |


### x claude skill suggest

根据当前项目的上下文文件，生成推荐的 skill 列表


- **使用**:

```sh
x claude skill suggest
```