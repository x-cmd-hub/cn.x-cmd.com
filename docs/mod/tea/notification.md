---
url: /mod/tea/notification.md
---
# x tea notification

notification 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tea notification ls](#x-tea-notification-ls) | 用交互式 UI 列出通知 |
| [x tea notification ll](#x-tea-notification-ll) | 用终端表格列出通知 |
| [x tea notification info](#x-tea-notification-info) | 显示通知详细信息 |
| [x tea notification mark](#x-tea-notification-mark) | 把通知标记为已读 |


### x tea notification ls

用交互式 UI 列出通知


- **使用**:

```sh
x tea notification|n ls
```

### x tea notification ll

用终端表格列出通知


- **使用**:

```sh
x tea notification|n ll
```

### x tea notification info

显示通知详细信息


- **使用**:

```sh
x tea notification|n info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 通知 ID |


### x tea notification mark

把通知标记为已读


- **使用**:

```sh
x tea notification|n mark <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 通知 ID |
