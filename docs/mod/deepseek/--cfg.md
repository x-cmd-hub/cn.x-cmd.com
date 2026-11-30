---
url: /mod/deepseek/--cfg.md
---
# x deepseek --cfg

配置管理，可管理 apikey、请求模型等配置

## 例子

设置默认使用 deepseek-reasoner 模型

```sh
x deepseek --cfg model="deepseek-reasoner"
```

输出 deepseek 模块的当前配置

```sh
x deepseek --cfg cat
```

## 使用

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | 获取当前会话设置的所有默认值 |


### x deepseek --cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x deepseek --cfg cat
```