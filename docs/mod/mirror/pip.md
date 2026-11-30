---
url: /mod/mirror/pip.md
---
# x mirror pip

设置 pip 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror pip ls](#x-mirror-pip-ls) | 列出当前可用的镜像源 |
| [x mirror pip set](#x-mirror-pip-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror pip current](#x-mirror-pip-current) | 获取当前的镜像源的 url |
| [x mirror pip unset](#x-mirror-pip-unset) | 将下载源设置为默认的源。 |


### x mirror pip ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror pip ls
```

### x mirror pip set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror pip set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror pip current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror pip current
```

### x mirror pip unset

将下载源设置为默认的源。


- **使用**:

```sh
x mirror pip unset
```