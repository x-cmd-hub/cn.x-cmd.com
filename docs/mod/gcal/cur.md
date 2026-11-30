---
url: /mod/gcal/cur.md
---
# x gcal cur

当前会话默认值管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gcal cur set](#x-gcal-cur-set) | 设置当前会话的默认值，包括国家码和日历类型 |


### x gcal cur set

设置当前会话的默认值，包括国家码和日历类型


- **使用**:

```sh
x gcal cur|--cur set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gcal cur set cc=](#x-gcal-cur-set-cc) | 节假日日历的默认国家码 |
| [x gcal cur set type=](#x-gcal-cur-set-type) | 日历格式类型 |


### x gcal cur set cc=

节假日日历的默认国家码


- **使用**:

```sh
x gcal cur|--cur set cc=
```

### x gcal cur set type=

日历格式类型


- **使用**:

```sh
x gcal cur|--cur set type=
```