---
url: /mod/gl/group.md
---
# x gl group

团队管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | 列出所有群组 |
| [x gl group info](#x-gl-group-info) | 显示群组信息 |
| [x gl group create](#x-gl-group-create) | 创建群组 |
| [x gl group edit](#x-gl-group-edit) | 更新群组 |
| [x gl group rm](#x-gl-group-rm) | 删除群组 |
| [x gl group member](#x-gl-group-member) | 群组成员管理 |
| [x gl group repo](#x-gl-group-repo) | 群组仓库管理 |
| [x gl group mr](#x-gl-group-mr) | 列出群组合并请求 |
| [x gl group variable](#x-gl-group-variable) | 群组变量管理 |


### x gl group ls

列出所有群组


- **使用**:

```sh
x gl group ls
```

### x gl group info

显示群组信息


- **使用**:

```sh
x gl group info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 或 .id=&lt;group_id&gt; |


### x gl group create

创建群组


- **使用**:

```sh
x gl group create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 群组的名称 |


### x gl group edit

更新群组


- **使用**:

```sh
x gl group edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 或 .id=&lt;group_id&gt; |


### x gl group rm

删除群组


- **使用**:

```sh
x gl group rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 或 .id=&lt;group_id&gt; |


### x gl group member

群组成员管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | 列出群组成员 |
| [x gl group member info](#x-gl-group-member-info) | 显示群组成员用户信息 |
| [x gl group member add](#x-gl-group-member-add) | 添加群组成员 |
| [x gl group member edit](#x-gl-group-member-edit) | 更新群组成员 |
| [x gl group member rm](#x-gl-group-member-rm) | 移除群组成员 |


### x gl group member ls

列出群组成员


- **使用**:

```sh
x gl group member ls
```

### x gl group member info

显示群组成员用户信息


- **使用**:

```sh
x gl group member info <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

添加群组成员


- **使用**:

```sh
x gl group member add <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

更新群组成员


- **使用**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

移除群组成员


- **使用**:

```sh
x gl group member rm <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

群组仓库管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | 列出所有群组 |


### x gl group repo ls

列出所有群组


- **使用**:

```sh
x gl group repo ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | ID 或群组路径 |


### x gl group mr

列出群组合并请求


- **使用**:

```sh
x gl group mr
```

### x gl group variable

群组变量管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | 列出群组变量 |
| [x gl group variable info](#x-gl-group-variable-info) | 显示群组变量信息 |
| [x gl group variable create](#x-gl-group-variable-create) | 创建群组变量 |
| [x gl group variable edit](#x-gl-group-variable-edit) | 更新群组变量 |
| [x gl group variable rm](#x-gl-group-variable-rm) | 删除群组变量 |


### x gl group variable ls

列出群组变量


- **使用**:

```sh
x gl group variable ls
```

### x gl group variable info

显示群组变量信息


- **使用**:

```sh
x gl group variable info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 变量的 key |


### x gl group variable create

创建群组变量


- **使用**:

```sh
x gl group variable create
```

### x gl group variable edit

更新群组变量


- **使用**:

```sh
x gl group variable edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 变量的 key |


### x gl group variable rm

删除群组变量


- **使用**:

```sh
x gl group variable rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 变量的 key |
