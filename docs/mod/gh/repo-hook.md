---
url: /mod/gh/repo-hook.md
---
# x gh repo hook

仓库钩子管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | 罗列仓库钩子 |
| [x gh repo hook create](#x-gh-repo-hook-create) | 创建仓库钩子 |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | 修改仓库钩子 |
| [x gh repo hook info](#x-gh-repo-hook-info) | 输出仓库钩子信息 |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | 删除仓库钩子 |


### x gh repo hook ls

罗列仓库钩子


- **使用**:

```sh
x gh repo hook ls
```

### x gh repo hook create

创建仓库钩子



::: tip
事件列表: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **使用**:

```sh
x gh repo hook create
```

### x gh repo hook edit

修改仓库钩子



::: tip
事件列表: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **使用**:

```sh
x gh repo hook edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子 ID (可通过 `x gh repo hook ls` 获取) |


### x gh repo hook info

输出仓库钩子信息


- **使用**:

```sh
x gh repo hook info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子 ID (可通过 `x gh repo hook ls` 获取) |


### x gh repo hook rm

删除仓库钩子


- **使用**:

```sh
x gh repo hook rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子 ID (可通过 `x gh repo hook ls` 获取) |
