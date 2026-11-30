---
url: /mod/mirror/pacman.md
---
# x mirror pacman

设置 pacman 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror pacman ls](#x-mirror-pacman-ls) | 列出当前可用的镜像源 |
| [x mirror pacman current](#x-mirror-pacman-current) | 获取当前的镜像源的 url |
| [x mirror pacman set](#x-mirror-pacman-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror pacman unset](#x-mirror-pacman-unset) | 复原镜像配置 |


### x mirror pacman ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror pacman ls
```

### x mirror pacman current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror pacman current
```

### x mirror pacman set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror pacman set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror pacman unset

复原镜像配置


- **使用**:

```sh
x mirror pacman unset
```