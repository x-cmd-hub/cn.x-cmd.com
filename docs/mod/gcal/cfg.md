---
url: /mod/gcal/cfg.md
---
# x gcal cfg

管理配置文件和偏好设置，例如国家代码和日历类型

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x gcal cfg cat](#x-gcal-cfg-cat) | 获取当前会话设置的所有默认值 |
| [x gcal cfg set](#x-gcal-cfg-set) | 设置当前会话的默认值，包括国家码和日历类型 |


### x gcal cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

设置当前会话的默认值，包括国家码和日历类型


- **使用**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | 节假日日历的默认国家码 |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | 日历格式类型 |


### x gcal cfg set cc=

节假日日历的默认国家码


- **使用**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

日历格式类型


- **使用**:

```sh
x gcal cfg|--cfg set type=
```