---
url: /mod/hn/cfg.md
---
# x hn cfg

配置管理，可管理数据存放时间，数据位置和代理等信息

## 使用

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x hn cfg cat](#x-hn-cfg-cat) | 获取当前会话设置的所有默认值 |


### x hn cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x hn cfg clear
```

### x hn cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x hn cfg cat
```