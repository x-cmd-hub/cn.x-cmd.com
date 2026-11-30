---
url: /mod/termux/sms.md
---
# x termux sms

手机短信管理.

## 例子

发送短信。

```sh
x termux sms send -n <telephone number> <content>
```

读取并列出短信内容

```sh
x termux sms ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | 发送短信。 |
| [x termux sms ls](#x-termux-sms-ls) | 读取并列出短信内容(默认使用 fzf 美化显示)。 |


### x termux sms send

发送短信。


- **使用**:

```sh
x termux sms send <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 短信内容。 |


### x termux sms ls

读取并列出短信内容(默认使用 fzf 美化显示)。


- **使用**:

```sh
x termux sms ls
```