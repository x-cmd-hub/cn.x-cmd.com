---
url: /mod/hub/access.md
---
# x hub access

访问控制 — 设置文件的公开或指定用户访问权限

## 例子

将云端文件设为公开可访问

```sh
x hub access set --public <path>
```

授权指定用户访问云端文件

```sh
x hub access set --user <username> <path>
```

授权多个用户访问云端文件（逗号分隔）

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

移除文件所有非拥有者的访问权限

```sh
x hub access unset <path>
```

移除指定用户的访问权限

```sh
x hub access unset --user <username> <path>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | 设置文件访问权限（公开或指定用户） |
| [x hub access unset](#x-hub-access-unset) | 撤销访问权限；不用 --user 时移除所有非拥有者，用 --user 时移除指定用户 |


### x hub access set

设置文件访问权限（公开或指定用户）


- **使用**:

```sh
x hub access set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 云端文件路径 |


### x hub access unset

撤销访问权限；不用 --user 时移除所有非拥有者，用 --user 时移除指定用户


- **使用**:

```sh
x hub access unset <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` |  |
