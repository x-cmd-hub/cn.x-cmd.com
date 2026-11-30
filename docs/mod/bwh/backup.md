---
url: /mod/bwh/backup.md
---
# x bwh backup

管理 VPS 的备份。

## 例子

列出当前 VPS 的所有可用备份。

```sh
x bwh backup list
```

将由 `<backupToken>` 标识的备份复制到快照。

```sh
x bwh backup copytosnapshot <backupToken>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | 获取自动备份列表。 |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | 复制由 Backuptoken 识别的备份中的备份中的快照。 |


### x bwh backup list

获取自动备份列表。


- **使用**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

复制由 Backuptoken 识别的备份中的备份中的快照。


- **使用**:

```sh
x bwh backup copytosnapshot
```