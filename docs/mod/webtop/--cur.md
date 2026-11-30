---
url: /mod/webtop/--cur.md
---
# x webtop --cur

管理当前会话的 webtop 配置

## 例子

设置当前会话启用 webtop 容器时默认使用 ubuntu 系统环境

```sh
x webtop --cur os=ubuntu
```

罗列当前会话设置的所有默认值

```sh
x webtop --cur ls
```

## 使用

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x webtop --cur ls](#x-webtop-cur-ls) | 罗列当前会话设置的所有默认值 |


### x webtop --cur clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

罗列当前会话设置的所有默认值


- **使用**:

```sh
x webtop --cur|cur ls
```