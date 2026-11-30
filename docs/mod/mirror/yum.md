---
url: /mod/mirror/yum.md
---
# x mirror yum

设置 yum 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | 列出当前可用的镜像源 |
| [x mirror yum current](#x-mirror-yum-current) | 获取当前的镜像源的 url |
| [x mirror yum set](#x-mirror-yum-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror yum unset](#x-mirror-yum-unset) | 将下载源设置为默认的源。 |


### x mirror yum ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror yum ls
```

### x mirror yum current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror yum current
```

### x mirror yum set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror yum set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror yum unset

将下载源设置为默认的源。


- **使用**:

```sh
x mirror yum unset
```