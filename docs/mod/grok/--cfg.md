---
url: /mod/grok/--cfg.md
---
# x grok --cfg

配置管理，可管理 apikey、请求模型等配置

## 使用

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x grok --cfg cat](#x-grok-cfg-cat) | 获取当前会话设置的所有默认值 |


### x grok --cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x grok --cfg cat
```