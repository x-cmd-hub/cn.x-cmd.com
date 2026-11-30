---
url: /mod/mirror/cargo.md
---
# x mirror cargo

设置 cargo 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | 列出当前可用的镜像源 |
| [x mirror cargo current](#x-mirror-cargo-current) | 获取当前的镜像源的 url |
| [x mirror cargo set](#x-mirror-cargo-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror cargo unset](#x-mirror-cargo-unset) | 将下载源设置为默认的源。 |


### x mirror cargo ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror cargo ls
```

### x mirror cargo current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror cargo current
```

### x mirror cargo set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror cargo set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror cargo unset

将下载源设置为默认的源。


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | 列出当前可以回滚的配置 |


### x mirror cargo unset ls

列出当前可以回滚的配置


- **使用**:

```sh
x mirror cargo unset ls
```