---
url: /mod/hostname.md
---
# x hostname

显示或设置系统主机名

## 例子

示例: 显示完整主机名

```sh
x hostname
```

示例: 显示短主机名

```sh
x hostname --short
```

示例: 设置主机名

```sh
x hostname set myhost
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hostname get](/mod/hostname/get.md) | 获取系统主机名（默认 --long） |
| [x hostname set](/mod/hostname/set.md) | 设置系统主机名（需要 sudo） |
