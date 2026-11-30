---
url: /mod/mirror/apk.md
---
# x mirror apk

设置 apk 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror apk ls](#x-mirror-apk-ls) | 列出当前可用的镜像源 |
| [x mirror apk current](#x-mirror-apk-current) | 获取当前的镜像源的 url |
| [x mirror apk set](#x-mirror-apk-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror apk unset](#x-mirror-apk-unset) | 将下载源设置为默认的源 |


### x mirror apk ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror apk ls
```

### x mirror apk current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror apk current
```

### x mirror apk set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror apk set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror apk unset

将下载源设置为默认的源


- **使用**:

```sh
x mirror apk unset
```