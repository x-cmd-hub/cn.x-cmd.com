---
url: /mod/mac/airdrop.md
---
# x mac airdrop

管理隔空投送（AirDrop）

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac airdrop status](#x-mac-airdrop-status) | 查看当前 AirDrop 的可见性状态 |
| [x mac airdrop set](#x-mac-airdrop-set) | 设置 AirDrop 的可见性 |


### x mac airdrop status

查看当前 AirDrop 的可见性状态


- **使用**:

```sh
x mac airdrop status
```

### x mac airdrop set

设置 AirDrop 的可见性


- **例子**:

查看当前 AirDrop 的可见性状态

```sh
x mac airdrop status
```

设置 AirDrop 仅允许联系人可见

```sh
x mac airdrop set contacts
```

- **使用**:

```sh
x mac airdrop set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 可见性模式<br>`everyone` &#124; `contacts` &#124; `off` |
