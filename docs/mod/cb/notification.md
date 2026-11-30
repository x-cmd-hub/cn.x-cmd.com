---
url: /mod/cb/notification.md
---
# x cb notification

notification 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cb notification ls](#x-cb-notification-ls) | 用交互式 UI 列出通知 |
| [x cb notification ll](#x-cb-notification-ll) | 用终端表格列出通知 |
| [x cb notification info](#x-cb-notification-info) | 显示通知详细信息 |
| [x cb notification mark](#x-cb-notification-mark) | 把通知标记为已读 |


### x cb notification ls

用交互式 UI 列出通知


- **使用**:

```sh
x cb notification|n ls
```

### x cb notification ll

用终端表格列出通知


- **使用**:

```sh
x cb notification|n ll
```

### x cb notification info

显示通知详细信息


- **使用**:

```sh
x cb notification|n info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 通知 ID |


### x cb notification mark

把通知标记为已读


- **使用**:

```sh
x cb notification|n mark <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 通知 ID |
