---
url: /mod/gh/notification.md
---
# x gh notification

通知管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh notification ls](#x-gh-notification-ls) | 用交互式 UI 列出通知 |
| [x gh notification ll](#x-gh-notification-ll) | 用终端表格列出通知 |
| [x gh notification info](#x-gh-notification-info) | 显示通知详细信息 |
| [x gh notification mark](#x-gh-notification-mark) | 把通知标记为已读 |


### x gh notification ls

用交互式 UI 列出通知


- **使用**:

```sh
x gh notification|n ls
```

### x gh notification ll

用终端表格列出通知


- **使用**:

```sh
x gh notification|n ll
```

### x gh notification info

显示通知详细信息


- **使用**:

```sh
x gh notification|n info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 通知 ID |


### x gh notification mark

把通知标记为已读


- **使用**:

```sh
x gh notification|n mark <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 通知 ID |
