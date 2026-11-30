---
url: /mod/gh/repo-collaborator.md
---
# x gh repo collaborator

仓库成员管理

## 例子

以列表格式罗列仓库 &lt;owner&gt;/&lt;repo&gt; 的成员

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

添加 &lt;user&gt; 成员到 &lt;org&gt;/&lt;repo&gt; 之中. 并赋予推送 &lt;push&gt; 权限

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | 交互式表格罗列仓库成员 |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | 罗列仓库成员 |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | 添加仓库成员 |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | 修改仓库成员权限 |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | 移除仓库成员 |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | 仓库成员邀请函管理 |


### x gh repo collaborator ls

交互式表格罗列仓库成员


- **使用**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

罗列仓库成员


- **例子**:

罗列当前用户仓库 &lt;repo&gt; 中的仓库成员

```sh
x gh repo collaborator ll --repo <repo>
```

罗列 &lt;org_path&gt;/&lt;repo&gt; 组织仓库中的仓库成员

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **使用**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

添加仓库成员


- **例子**:

添加 &lt;user&gt; 成员到 &lt;org&gt;/&lt;repo&gt; 之中. 并赋予推送 &lt;push&gt; 权限

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **使用**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |
| `#n` | 用户空间地址 |


### x gh repo collaborator edit

修改仓库成员权限


- **例子**:

修改&lt;org&gt;/&lt;repo&gt; 之中的 &lt;user&gt; 成员权限为 push 权限

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **使用**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gh repo collaborator rm

移除仓库成员


- **使用**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |
| `#n` | 用户空间地址 |


### x gh repo collaborator invitation

仓库成员邀请函管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | 罗列仓库或当前用户的邀请函 |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | 修改仓库邀请函权限 |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | 接受邀请函 |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | 拒绝并删除邀请函 |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | 取消仓库发出的邀请函 |


### x gh repo collaborator invitation ls

罗列仓库或当前用户的邀请函


- **使用**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

修改仓库邀请函权限


- **使用**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 邀请函 ID (可通过 `x gh repo collaborator invitation ls` 获取) |


### x gh repo collaborator invitation accept

接受邀请函


- **使用**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 邀请函 ID (可通过 `x gh repo collaborator invitation ls` 获取) |
| `#n` | 邀请函 ID |


### x gh repo collaborator invitation rm

拒绝并删除邀请函


- **使用**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 邀请函 ID (可通过 `x gh repo collaborator invitation ls` 获取) |
| `#n` | 邀请函 ID |


### x gh repo collaborator invitation cancel

取消仓库发出的邀请函


- **使用**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 邀请函 ID (可通过 `x gh repo collaborator invitation ls` 获取) |
| `#n` | 邀请函 ID |
