---
url: /mod/mirror/pnpm.md
---
# x mirror pnpm

设置 pnpm 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror pnpm ls](#x-mirror-pnpm-ls) | 列出当前可用的镜像源 |
| [x mirror pnpm set](#x-mirror-pnpm-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror pnpm current](#x-mirror-pnpm-current) | 获取当前的镜像源的 url |
| [x mirror pnpm unset](#x-mirror-pnpm-unset) | 将下载源设置为默认的源。 |


### x mirror pnpm ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror pnpm ls
```

### x mirror pnpm set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror pnpm set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror pnpm current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror pnpm current
```

### x mirror pnpm unset

将下载源设置为默认的源。


- **使用**:

```sh
x mirror pnpm unset
```