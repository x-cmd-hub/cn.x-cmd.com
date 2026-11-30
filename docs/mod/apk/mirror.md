---
url: /mod/apk/mirror.md
---
# x apk mirror

设置 apk 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x apk mirror ls](#x-apk-mirror-ls) | 列出当前可用的镜像源 |
| [x apk mirror current](#x-apk-mirror-current) | 获取当前的镜像源的 url |
| [x apk mirror set](#x-apk-mirror-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x apk mirror unset](#x-apk-mirror-unset) | 将下载源设置为默认的源 |


### x apk mirror ls

列出当前可用的镜像源


- **使用**:

```sh
x apk mirror ls
```

### x apk mirror current

获取当前的镜像源的 url


- **使用**:

```sh
x apk mirror current
```

### x apk mirror set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x apk mirror set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x apk mirror unset

将下载源设置为默认的源


- **使用**:

```sh
x apk mirror unset
```