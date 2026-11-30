---
url: /mod/mirror/apt.md
---
# x mirror apt

设置 apt 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | 列出当前可用的镜像源 |
| [x mirror apt current](#x-mirror-apt-current) | 获取当前的镜像源的 url |
| [x mirror apt set](#x-mirror-apt-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror apt unset](#x-mirror-apt-unset) | 复原镜像配置 |


### x mirror apt ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror apt ls
```

### x mirror apt current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror apt current
```

### x mirror apt set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror apt set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror apt unset

复原镜像配置


- **使用**:

```sh
x mirror apt unset
```