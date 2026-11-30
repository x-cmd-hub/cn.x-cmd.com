---
url: /mod/gh/package.md
---
# x gh package

GitHub packages 管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | 罗列所属空间地址包列表 |
| [x gh package info](#x-gh-package-info) | 输出软件包信息 |
| [x gh package rm](#x-gh-package-rm) | 删除软件包 |
| [x gh package tag](#x-gh-package-tag) | 软件包标记管理 |


### x gh package ls

罗列所属空间地址包列表


- **例子**:

列出 github 上 google 所属空间的关于容器的包

```sh
x gh package ls --owner google --package_type container
```

- **使用**:

```sh
x gh package ls
```

### x gh package info

输出软件包信息


- **例子**:

查看 slo-generator 软件包的信息

```sh
x gh package info --owner google --package_type container slo-generator
```

- **使用**:

```sh
x gh package info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包的名称 |


### x gh package rm

删除软件包


- **例子**:

删除 slo-generator 软件包的信息

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **使用**:

```sh
x gh package rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 包的名称 |


### x gh package tag

软件包标记管理


- **例子**:

列出 slo-generator 所有的标记

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | 罗列所属空间地址包标记列表 |
| [x gh package tag info](#x-gh-package-tag-info) | 获取输出软件包标记信息 |
| [x gh package tag rm](#x-gh-package-tag-rm) | 删除软件包标记 |


### x gh package tag ls

罗列所属空间地址包标记列表


- **使用**:

```sh
x gh package tag ls
```

### x gh package tag info

获取输出软件包标记信息


- **例子**:

获取 slo-generator 软件包的标记， 标记 ID 为 179480285

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **使用**:

```sh
x gh package tag info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包标记号 ID (可通过 `x gh package tag ls` 获取) |


### x gh package tag rm

删除软件包标记


- **例子**:

删除 slo-generator 软件包的标记， 标记 ID 为 179480285

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **使用**:

```sh
x gh package tag rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包标记号 ID (可通过 `x gh package tag ls` 获取) |
