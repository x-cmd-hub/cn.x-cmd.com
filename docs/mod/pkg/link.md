---
url: /mod/pkg/link.md
---
# x pkg link

将包的 shim 可执行文件软链接到 pkg 的公共 bin 目录（该目录已在全局 PATH 中），全局持久启用该包

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | 将指定 pkg 包注册到全局环境中 |
| [x pkg link rm](#x-pkg-link-rm) | 将指定 pkg 包从全局环境中注销 |
| [x pkg link exist](#x-pkg-link-exist) | 检查指定 pkg 包是否已注册到全局环境 |
| [x pkg link ls](#x-pkg-link-ls) | 列出注册到全局环境的 pkg 包 |


### x pkg link add

将指定 pkg 包注册到全局环境中


- **使用**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 包名 |
| `#2` | 包的版本，若不指定则使用默认版本 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sociality` |  | 设置指定 pkg 包的 sociality，[app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |


### x pkg link rm

将指定 pkg 包从全局环境中注销


- **使用**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 包名 |
| `#2` | 包的版本，若不指定则使用默认版本 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |


### x pkg link exist

检查指定 pkg 包是否已注册到全局环境


- **使用**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 包名 |
| `#2` | 包的版本，若不指定则使用默认版本 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |


### x pkg link ls

列出注册到全局环境的 pkg 包


- **使用**:

```sh
x pkg link ls [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |
