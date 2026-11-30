---
url: /mod/ip/cidr.md
---
# x ip cidr

显示 IP 地址 CIDR 的相关信息

## 例子

显示 192.168.1.0/24 的分类信息以及 CIDR 信息

```sh
x ip cidr 192.168.1.0/24
```

显示 192.168.1.0/24 的分类信息以及 CIDR 信息

```sh
x ip 192.168.1.0/24
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | 详解 RFC 3330 中定义的地址块的使用 |
| [x ip cidr info](#x-ip-cidr-info) | 显示 IP 地址的分类属性以及子网地址、子网 IP 数目 |


### x ip cidr ls

详解 RFC 3330 中定义的地址块的使用


- **例子**:

显示 RFC 3330 中定义的地址块及其用途

```sh
x ip cidr ls
```

将 RFC 3330 中定义的地址块及其用途输入到管道中(自动采用 tsv 格式输出), 用 awk 打印 1和3 两列

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

采用 csv 格式显示 RFC 3330 中定义的地址块及其用途

```sh
x ip cidr ls --csv
```

- **使用**:

```sh
x ip cidr ls
```

### x ip cidr info

显示 IP 地址的分类属性以及子网地址、子网 IP 数目


- **使用**:

```sh
x ip cidr info
```