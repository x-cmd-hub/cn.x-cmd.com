---
url: /mod/gt/avatar.md
---
# x gt avatar

用户地址薄管理

## 例子

添加 user &lt;user_path&gt; 到当前会话的 addressbook
使用用户地址薄 &lt;key&gt; 记录的 &lt;user_path&gt; 来添加为仓库成员


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | 罗列当前会话记录的所有地址薄 |
| [x gt avatar add](#x-gt-avatar-add) | 添加或修改地址薄中的 key 和 value |
| [x gt avatar get](#x-gt-avatar-get) | 通过 key 获取地址薄记录的 value |


### x gt avatar ls

罗列当前会话记录的所有地址薄


- **使用**:

```sh
x gt avatar ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--raw` | 输出格式为 键=值 |


### x gt avatar add

添加或修改地址薄中的 key 和 value


- **使用**:

```sh
x gt avatar add|put <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 地址薄键 |
| `#2` | 地址薄值 |


### x gt avatar get

通过 key 获取地址薄记录的 value


- **使用**:

```sh
x gt avatar get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 地址薄键 |
