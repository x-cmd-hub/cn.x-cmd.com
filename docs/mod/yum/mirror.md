---
url: /mod/yum/mirror.md
---
# x yum mirror

设置 yum 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | 列出当前可用的镜像源 |
| [x yum mirror current](#x-yum-mirror-current) | 获取当前的镜像源的 url |
| [x yum mirror set](#x-yum-mirror-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x yum mirror unset](#x-yum-mirror-unset) | 将下载源设置为默认的源。 |


### x yum mirror ls

列出当前可用的镜像源


- **使用**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

获取当前的镜像源的 url


- **使用**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x yum mirror|--xmirror set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x yum mirror unset

将下载源设置为默认的源。


- **使用**:

```sh
x yum mirror|--xmirror unset
```