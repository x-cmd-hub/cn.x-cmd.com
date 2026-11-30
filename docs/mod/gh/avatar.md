---
url: /mod/gh/avatar.md
---
# x gh avatar

用户地址薄管理

## 例子

添加 user &lt;user_path&gt; 到当前会话的 addressbook
使用用户地址薄 &lt;key&gt; 记录的 &lt;user_path&gt; 来添加为仓库成员


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | 罗列当前会话记录的所有地址薄 |
| [x gh avatar add](#x-gh-avatar-add) | 添加或修改地址薄中的 key 和 value |
| [x gh avatar get](#x-gh-avatar-get) | 通过 key 获取地址薄记录的 value |


### x gh avatar ls

罗列当前会话记录的所有地址薄


- **使用**:

```sh
x gh avatar ls
```

### x gh avatar add

添加或修改地址薄中的 key 和 value


- **使用**:

```sh
x gh avatar add|put <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 地址薄键 |
| `#2` | 地址薄值 |


### x gh avatar get

通过 key 获取地址薄记录的 value


- **使用**:

```sh
x gh avatar get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 地址薄键 |
