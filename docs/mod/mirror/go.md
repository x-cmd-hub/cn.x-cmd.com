---
url: /mod/mirror/go.md
---
# x mirror go

设置 go 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror go ls](#x-mirror-go-ls) | 列出当前可用的镜像源 |
| [x mirror go current](#x-mirror-go-current) | 获取当前的镜像源的 url |
| [x mirror go set](#x-mirror-go-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror go unset](#x-mirror-go-unset) | 将下载源设置为默认的源。 |


### x mirror go ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror go ls
```

### x mirror go current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror go current
```

### x mirror go set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror go set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror go unset

将下载源设置为默认的源。


- **使用**:

```sh
x mirror go unset
```