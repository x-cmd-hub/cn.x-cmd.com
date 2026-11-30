---
url: /mod/cb/avatar.md
---
# x cb avatar

用户地址薄管理

## 例子

添加 user &lt;user_path&gt; 到当前会话的 addressbook

```sh
x cb avatar add <key> <user_path>
```

使用用户地址薄 &lt;key&gt; 记录的 &lt;user_path&gt; 来添加为仓库成员

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | 罗列当前会话记录的所有地址薄 |
| [x cb avatar add](#x-cb-avatar-add) | 添加或修改地址薄中的 key 和 value |
| [x cb avatar get](#x-cb-avatar-get) | 通过 key 获取地址薄记录的 value |


### x cb avatar ls

罗列当前会话记录的所有地址薄


- **使用**:

```sh
x cb avatar ls
```

### x cb avatar add

添加或修改地址薄中的 key 和 value


- **使用**:

```sh
x cb avatar add|put <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 地址薄键 |
| `#2` | 地址薄值 |


### x cb avatar get

通过 key 获取地址薄记录的 value


- **使用**:

```sh
x cb avatar get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 地址薄键 |
