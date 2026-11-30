---
url: /mod/dnf/mirror.md
---
# x dnf mirror

设置 dnf 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | 列出当前可用的镜像源 |
| [x dnf mirror current](#x-dnf-mirror-current) | 获取当前的镜像源的 url |
| [x dnf mirror set](#x-dnf-mirror-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x dnf mirror unset](#x-dnf-mirror-unset) | 将下载源设置为默认的源。 |


### x dnf mirror ls

列出当前可用的镜像源


- **使用**:

```sh
x dnf mirror ls
```

### x dnf mirror current

获取当前的镜像源的 url


- **使用**:

```sh
x dnf mirror current
```

### x dnf mirror set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x dnf mirror set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x dnf mirror unset

将下载源设置为默认的源。


- **使用**:

```sh
x dnf mirror unset
```