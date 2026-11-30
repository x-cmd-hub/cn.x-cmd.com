---
url: /mod/mirror/npm.md
---
# x mirror npm

设置 npm 的镜像源

## 例子

列出可用的 npm 镜像源

```sh
x mirror npm ls
```

获取 npm 当前使用的镜像源 url

```sh
x mirror npm current
```

设置 npm 使用阿里云镜像源

```sh
x mirror npm set npmmirror
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | 列出当前可用的镜像源 |
| [x mirror npm set](#x-mirror-npm-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x mirror npm current](#x-mirror-npm-current) | 获取当前的镜像源的 url |
| [x mirror npm unset](#x-mirror-npm-unset) | 将下载源设置为默认的源 |


### x mirror npm ls

列出当前可用的镜像源


- **使用**:

```sh
x mirror npm ls
```

### x mirror npm set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用**:

```sh
x mirror npm set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x mirror npm current

获取当前的镜像源的 url


- **使用**:

```sh
x mirror npm current
```

### x mirror npm unset

将下载源设置为默认的源


- **使用**:

```sh
x mirror npm unset
```