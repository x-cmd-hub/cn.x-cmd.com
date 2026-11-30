---
url: /mod/claude/attribution.md
---
# x claude attribution

管理 AI 生成内容的署名配置

## 例子

设置默认的 AI 署名信息

```sh
x claude attr use
```

将默认署名设置为指定的 Co-Authored-By 消息

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

在全局环境中设置默认的 AI 署名信息

```sh
x claude attr use -g
```

显示当前的署名配置

```sh
x claude attr cat
```

显示全局环境中的署名配置

```sh
x claude attr cat -g
```

移除署名配置

```sh
x claude attr rm
```

移除全局环境中的署名配置

```sh
x claude attr rm -g
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | 设置提交署名信息 |
| [x claude attribution rm](#x-claude-attribution-rm) | 移除提交署名配置 |
| [x claude attribution cat](#x-claude-attribution-cat) | 显示当前署名配置文件内容 |


### x claude attribution use

设置提交署名信息


- **使用**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | 指定共同作者名称 |
| `--msg` |  |  |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-g`, `--global` | 在全局用户环境中设置署名 |


### x claude attribution rm

移除提交署名配置


- **使用**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-g`, `--global` | 在全局用户环境中移除署名 |


### x claude attribution cat

显示当前署名配置文件内容


- **使用**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-g`, `--global` | 显示全局用户环境中的署名配置 |
