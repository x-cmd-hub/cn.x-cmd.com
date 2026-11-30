---
url: /mod/cve/repo.md
---
# x cve repo

管理 CVEProject/cvelistV5 的完整本地克隆（旧接口）

## 例子

将 CVEProject/cvelistV5 克隆或拉取到本地缓存

```sh
x cve repo update
```

cd 进入本地 cvelistV5 克隆（若不存在则创建）

```sh
x cve repo cd
```

从本地克隆打印指定 CVE id 的原始 JSON

```sh
x cve repo info CVE-2024-0001
```

打印本地克隆下所有 CVE JSON 文件路径

```sh
x cve repo all
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | 若本地无 cvelistV5 克隆则克隆，否则执行 git pull |
| [x cve repo cd](#x-cve-repo-cd) | 确保本地克隆存在后 cd 进去 |
| [x cve repo info](#x-cve-repo-info) | 从本地克隆打印指定 CVE id 的原始 JSON |
| [x cve repo all](#x-cve-repo-all) | 列出本地克隆下所有 CVE JSON 文件路径 |


### x cve repo update

若本地无 cvelistV5 克隆则克隆，否则执行 git pull


- **使用**:

```sh
x cve repo update
```

### x cve repo cd

确保本地克隆存在后 cd 进去


- **使用**:

```sh
x cve repo cd
```

### x cve repo info

从本地克隆打印指定 CVE id 的原始 JSON


- **使用**:

```sh
x cve repo info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | CVE id，例如 CVE-2024-0001 |


### x cve repo all

列出本地克隆下所有 CVE JSON 文件路径


- **使用**:

```sh
x cve repo all
```