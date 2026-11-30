---
url: /mod/mac/name.md
---
# x mac name

管理设备的名称

## 例子

获取当前 macOS 设备的名称信息

```sh
x mac name get
```

将设备名称设置为 "MyMac"

```sh
x mac name set MyMac
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | 获取当前的主机名信息，如计算机名、主机名、本地主机名等 |
| [x mac name set](#x-mac-name-set) | 设置 macOS 设备的名称，应用于计算机名、主机名、本地主机名和 NetBIOS 名称 |


### x mac name get

获取当前的主机名信息，如计算机名、主机名、本地主机名等


- **使用**:

```sh
x mac name get
```

### x mac name set

设置 macOS 设备的名称，应用于计算机名、主机名、本地主机名和 NetBIOS 名称


- **使用**:

```sh
x mac name set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 需要设置的新名称 |
