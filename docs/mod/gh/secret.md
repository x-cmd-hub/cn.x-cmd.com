---
url: /mod/gh/secret.md
---
# x gh secret

GitHub secret 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | 罗列 secrets |
| [x gh secret set](#x-gh-secret-set) | 创建或更新 secrets |
| [x gh secret rm](#x-gh-secret-rm) | 移除 secrets |


### x gh secret ls

罗列 secrets


- **例子**:

罗列 x-cmd 组织 secrets

```sh
x gh secret ls --org x-cmd
```

- **使用**:

```sh
x gh secret ls
```

### x gh secret set

创建或更新 secrets


- **例子**:

创建或更新 &lt;org_name&gt; 组织的 action secrets

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

创建或更新 &lt;owner/repo&gt; 仓库的 action secrets

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

从 ".env" 文件导入并设置多个 secrets 给 &lt;owner/repo&gt; 仓库的 action secrets

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **使用**:

```sh
x gh secret set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标 secrets. &lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

移除 secrets


- **使用**:

```sh
x gh secret rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | secret 的名称 |
