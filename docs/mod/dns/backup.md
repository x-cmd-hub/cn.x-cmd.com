---
url: /mod/dns/backup.md
---
# x dns backup

将当前 DNS 状态保存到命名备份


::: tip 备份文件存放在 `$___X_CMD_ROOT_DATA/dns/backup/<name>.json`。
配合 `x dns restore` 使用，可在更换 DNS 前保存当前状态。
:::


## 使用

```sh
x dns backup
```