---
url: /mod/llmf/--cfg.md
---
# x llmf --cfg

配置管理，查看和修改持久化配置

## 使用

```sh
x llmf --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x llmf --cfg clear](#x-llmf-cfg-clear) | 清除当前会话的自定义配置，恢复默认值 |
| [x llmf --cfg cat](#x-llmf-cfg-cat) | 查看当前所有配置项的值 |


### x llmf --cfg clear

清除当前会话的自定义配置，恢复默认值


- **使用**:

```sh
x llmf --cfg clear
```

### x llmf --cfg cat

查看当前所有配置项的值


- **使用**:

```sh
x llmf --cfg cat
```