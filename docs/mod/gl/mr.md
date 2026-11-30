---
url: /mod/gl/mr.md
---
# x gl mr

`x gl repo mr` 的简写别名

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl mr ls](#x-gl-mr-ls) | 罗列项目合并请求 |
| [x gl mr create](#x-gl-mr-create) | 创建项目合并请求 |
| [x gl mr edit](#x-gl-mr-edit) | 更新项目合并请求 |
| [x gl mr merge](#x-gl-mr-merge) | 合并项目合并请求 |
| [x gl mr rm](#x-gl-mr-rm) | 删除项目合并请求 |
| [x gl mr info](#x-gl-mr-info) | 获取项目合并请求信息 |


### x gl mr ls

罗列项目合并请求


- **使用**:

```sh
x gl mr ls
```

### x gl mr create

创建项目合并请求


- **例子**:

在 &lt;owner/repo&gt; 项目中创建标题为 &lt;title&gt; 从 &lt;source_branch&gt; 分支到 &lt;target_branch&gt; 分支的合并请求

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **使用**:

```sh
x gl mr create
```

### x gl mr edit

更新项目合并请求


- **例子**:

修改 &lt;owner/repo&gt; 项目中合并请求 id 为 16533 的标题

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **使用**:

```sh
x gl mr edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 合并请求 id |


### x gl mr merge

合并项目合并请求


- **例子**:

合并 &lt;owner/repo&gt; 项目中 id 为 16533 的合并请求

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **使用**:

```sh
x gl mr merge <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 合并请求 id |


### x gl mr rm

删除项目合并请求


- **例子**:

删除 &lt;owner/repo&gt; 项目中 id 为 16533 的合并请求

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **使用**:

```sh
x gl mr rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 合并请求 id |


### x gl mr info

获取项目合并请求信息


- **例子**:

获取 &lt;owner/repo&gt; 项目中 id 为 16533 的合并请求信息

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **使用**:

```sh
x gl mr info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 合并请求 id |
