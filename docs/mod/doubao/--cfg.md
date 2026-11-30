---
url: /mod/doubao/--cfg.md
---
# x doubao --cfg

配置管理，可管理 apikey、请求模型等配置

## 例子

设置默认使用 doubao-seed-evolving 模型

```sh
x doubao --cfg model="doubao-seed-evolving"
```

输出 doubao 模块的当前配置

```sh
x doubao --cfg cat
```

## 使用

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | 获取当前会话设置的所有默认值 |


### x doubao --cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x doubao --cfg cat
```