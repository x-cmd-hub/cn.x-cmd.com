---
url: /mod/winget/mirror.md
---
# x winget mirror

管理 winget 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x winget mirror set](#x-winget-mirror-set) | 设置 winget 的镜像源 |
| [x winget mirror unset](#x-winget-mirror-unset) | 取消设置的镜像源 |
| [x winget mirror ls](#x-winget-mirror-ls) | 列出 winget 所有可用镜像源 |
| [x winget mirror current](#x-winget-mirror-current) | 显示 winget 当前镜像源 |


### x winget mirror set

设置 winget 的镜像源


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x winget mirror set ustc](#x-winget-mirror-set-ustc) | 设置 USTC 镜像源，它将替换 “ustc” 源 |


### x winget mirror set ustc

设置 USTC 镜像源，它将替换 “ustc” 源


- **使用**:

```sh
x winget mirror set ustc
```

### x winget mirror unset

取消设置的镜像源


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x winget mirror unset ustc](#x-winget-mirror-unset-ustc) | 重置 USTC 镜像源 |
| [x winget mirror unset all](#x-winget-mirror-unset-all) | 强制重置所有镜像源 |


### x winget mirror unset ustc

重置 USTC 镜像源


- **使用**:

```sh
x winget mirror unset ustc
```

### x winget mirror unset all

强制重置所有镜像源


- **使用**:

```sh
x winget mirror unset all
```

### x winget mirror ls

列出 winget 所有可用镜像源


- **使用**:

```sh
x winget mirror ls
```

### x winget mirror current

显示 winget 当前镜像源


- **使用**:

```sh
x winget mirror current
```