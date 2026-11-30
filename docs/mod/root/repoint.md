---
url: /mod/root/repoint.md
---
# x root repoint

管理 x-cmd 根目录（`___X_CMD_ROOT`）的实际指向 — 把根目录实例文件夹迁移到其它位置，原位置留下符号链接

## 例子

查看 x-cmd 根目录实际指向的路径

```sh
x root repoint
```

把根目录实例文件夹迁移到 ~/disk2/x-cmd-root，原路径 ___X_CMD_ROOT 保留为指向它的符号链接

```sh
x root repoint apply ~/disk2/x-cmd-root
```

撤销 repoint，把根目录实例文件夹移回默认路径

```sh
x root repoint revoke
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | 查看 x-cmd 根目录实际指向的路径（解析符号链接后的真实路径） |
| [x root repoint apply](#x-root-repoint-apply) | 把 x-cmd 根目录实例文件夹迁移到目标路径，并让 `___X_CMD_ROOT` 通过符号链接指向它（目标路径必须不存在） |
| [x root repoint revoke](#x-root-repoint-revoke) | 撤销 repoint — 把根目录实例文件夹移回 `___X_CMD_ROOT` 默认路径，并移除符号链接 |


### x root repoint current

查看 x-cmd 根目录实际指向的路径（解析符号链接后的真实路径）


- **使用**:

```sh
x root repoint current
```

### x root repoint apply

把 x-cmd 根目录实例文件夹迁移到目标路径，并让 `___X_CMD_ROOT` 通过符号链接指向它（目标路径必须不存在）


- **例子**:

把根目录实例文件夹迁移到 ~/disk2/x-cmd-root，`___X_CMD_ROOT` 变为指向它的符号链接

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **使用**:

```sh
x root repoint apply <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标文件夹路径（必须不存在，迁移时会自动创建） |


### x root repoint revoke

撤销 repoint — 把根目录实例文件夹移回 `___X_CMD_ROOT` 默认路径，并移除符号链接


- **例子**:

移回默认路径，恢复 `___X_CMD_ROOT` 为真实文件夹

```sh
x root repoint revoke
```

- **使用**:

```sh
x root repoint revoke
```