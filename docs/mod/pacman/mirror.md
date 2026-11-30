---
url: /mod/pacman/mirror.md
---
# x pacman mirror

显示或更改 pacman 当前使用的镜像

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | 列出当前可用的镜像源 |
| [x pacman mirror current](#x-pacman-mirror-current) | 获取当前的镜像源的 url |
| [x pacman mirror set](#x-pacman-mirror-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x pacman mirror unset](#x-pacman-mirror-unset) | 复原镜像配置 |


### x pacman mirror ls

列出当前可用的镜像源


- **使用**:

```sh
x pacman mirror ls
```

### x pacman mirror current

获取当前的镜像源的 url


- **使用**:

```sh
x pacman mirror current
```

### x pacman mirror set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x pacman mirror set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x pacman mirror unset

复原镜像配置


- **使用**:

```sh
x pacman mirror unset
```