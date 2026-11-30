---
url: /mod/lms/--cfg.md
---
# x lms --cfg

配置管理

## 使用

```sh
x lms --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` &#124; `maxtoken=` &#124; `temperature=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x lms --cfg clear](#x-lms-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x lms --cfg cat](#x-lms-cfg-cat) | 获取当前会话设置的所有默认值 |


### x lms --cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x lms --cfg clear
```

### x lms --cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x lms --cfg cat
```