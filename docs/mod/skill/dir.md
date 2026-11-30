---
url: /mod/skill/dir.md
---
# x skill dir

总结、列出指定的 Skill 目录

## 例子

示例: 列出指定目录下的 skills

```sh
x skill dir ls --ws /path/to/test
```

示例: 统计工作区 skill 目录信息

```sh
x skill dir sum --ws /path/to/test
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x skill dir ls](#x-skill-dir-ls) | 列出指定目录下的 skills |
| [x skill dir sum](#x-skill-dir-sum) | 统计 skill 目录信息 |


### x skill dir ls

列出指定目录下的 skills


- **例子**:

示例: 列出指定目录下的 skills

```sh
x skill dir ls --ws /path/to/test
```

- **使用**:

```sh
x skill dir ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ws` | 目录路径 |


### x skill dir sum

统计 skill 目录信息


- **例子**:

示例: 统计工作区 skill 目录信息

```sh
x skill dir sum --ws /path/to/test
```

- **使用**:

```sh
x skill dir sum [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--ws` | 目录路径 |
