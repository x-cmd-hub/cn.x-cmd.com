---
url: /mod/umami/cur.md
---
# x umami cur

管理当前会话的 umami 模块配置

## 使用

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x umami cur ls](#x-umami-cur-ls) | 罗列当前会话设置的所有默认值 |


### x umami cur clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **例子**:

清除当前会话所有配置

```sh
x umami cur clear
```

- **使用**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

罗列当前会话设置的所有默认值


- **例子**:

查看当前会话配置

```sh
x umami cur ls
```

- **使用**:

```sh
x umami cur|--cur ls
```