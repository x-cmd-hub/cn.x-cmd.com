---
url: /mod/gemini/cli.md
---
# x gemini cli

调用 Google 官方推出的 Gemini CLI


::: tip
Gemini CLI: https://github.com/google-gemini/gemini-cli
:::


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | 管理用户级 Gemini CLI 中的 skill 机制 |


### x gemini cli skill

管理用户级 Gemini CLI 中的 skill 机制


- **例子**:

在全局用户环境中启用 anthropics 的 docx

```sh
x gemini cli skill use anthropics/docx
```

在全局用户环境中停用 anthropics 的 docx

```sh
x gemini cli skill unuse anthropics/docx
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | 显示指定 Skill 的索引信息 |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | 列出可添加的 skill 列表 |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | 列出已经激活的 skill 列表 |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | 添加 skill 到用户或项目中 |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | 删除用户或项目中的 skill |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | 在全局用户环境中启用指定的 Skill |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | 在全局用户环境中停用指定的 Skill |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | 根据当前项目的上下文文件，生成推荐的 skill 列表 |


### x gemini cli skill info

显示指定 Skill 的索引信息


- **使用**:

```sh
x gemini cli skill info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定 Skill 的 ID |


### x gemini cli skill ll

列出可添加的 skill 列表


- **使用**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

列出已经激活的 skill 列表


- **使用**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

添加 skill 到用户或项目中


- **使用**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要添加的 skill ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--global`, `-g` | 在全局用户环境中添加 skill |


### x gemini cli skill rm

删除用户或项目中的 skill


- **使用**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要删除的 skill ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--global`, `-g` | 在全局用户环境中删除 skill |


### x gemini cli skill use

在全局用户环境中启用指定的 Skill


- **使用**:

```sh
x gemini cli skill use <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | skill ID |


### x gemini cli skill unuse

在全局用户环境中停用指定的 Skill


- **使用**:

```sh
x gemini cli skill unuse <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | skill ID |


### x gemini cli skill suggest

根据当前项目的上下文文件，生成推荐的 skill 列表


- **使用**:

```sh
x gemini cli skill suggest
```