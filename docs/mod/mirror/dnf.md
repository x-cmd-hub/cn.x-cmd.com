---
url: /mod/mirror/dnf.md
---
# x mirror dnf

设置 dnf 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | 列出当前可用的镜像源 |
| [x mirror dnf current](#x-mirror-dnf-current) | 获取当前的镜像源的 url |
| [x mirror dnf set](#x-mirror-dnf-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror dnf unset](#x-mirror-dnf-unset) | 将下载源设置为默认的源。 |


### x mirror dnf ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror dnf ls
```

### x mirror dnf current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror dnf current
```

### x mirror dnf set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror dnf set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror dnf unset

将下载源设置为默认的源。


- **使用**:

```sh
x mirror dnf unset
```