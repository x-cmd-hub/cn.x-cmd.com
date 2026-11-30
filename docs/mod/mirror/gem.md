---
url: /mod/mirror/gem.md
---
# x mirror gem

设置 gem 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror gem ls](#x-mirror-gem-ls) | 列出当前可用的镜像源 |
| [x mirror gem current](#x-mirror-gem-current) | 获取当前的镜像源的 url |
| [x mirror gem set](#x-mirror-gem-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror gem unset](#x-mirror-gem-unset) | 将下载源设置为默认的源。 |


### x mirror gem ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror gem ls
```

### x mirror gem current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror gem current
```

### x mirror gem set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror gem set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror gem unset

将下载源设置为默认的源。


- **使用**:

```sh
x mirror gem unset
```