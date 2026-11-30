---
url: /mod/gl/avatar.md
---
# x gl avatar

用户地址薄管理

## 例子

添加 user &lt;user_id&gt; 到当前会话的 addressbook
使用用户地址薄 &lt;key&gt; 记录的 &lt;user_id&gt; 来添加为仓库成员


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | 罗列当前会话记录的所有地址薄 |
| [x gl avatar add](#x-gl-avatar-add) | 添加或修改地址薄中的 key 和 value |
| [x gl avatar get](#x-gl-avatar-get) | 通过 key 获取地址薄记录的 value |


### x gl avatar ls

罗列当前会话记录的所有地址薄


- **使用**:

```sh
x gl avatar ls
```

### x gl avatar add

添加或修改地址薄中的 key 和 value


- **使用**:

```sh
x gl avatar add|put <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 地址薄键 |
| `#2` | 地址薄值 |


### x gl avatar get

通过 key 获取地址薄记录的 value


- **使用**:

```sh
x gl avatar get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 地址薄键 |
