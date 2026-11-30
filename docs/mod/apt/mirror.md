---
url: /mod/apt/mirror.md
---
# x apt mirror

设置 apt 的镜像源

## 例子

设置 apt 镜像源为清华大学镜像源（TUNA）

```sh
x apt mirror set tuna
```

列出当前可用的镜像源

```sh
x apt mirror ls
```

复原镜像配置

```sh
x apt mirror unset
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | 列出当前可用的镜像源 |
| [x apt mirror current](#x-apt-mirror-current) | 获取当前的镜像源的 url |
| [x apt mirror set](#x-apt-mirror-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x apt mirror unset](#x-apt-mirror-unset) | 复原镜像配置 |


### x apt mirror ls

列出当前可用的镜像源


- **使用**:

```sh
x apt mirror ls
```

### x apt mirror current

获取当前的镜像源的 url


- **使用**:

```sh
x apt mirror current
```

### x apt mirror set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x apt mirror set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x apt mirror unset

复原镜像配置


- **使用**:

```sh
x apt mirror unset
```