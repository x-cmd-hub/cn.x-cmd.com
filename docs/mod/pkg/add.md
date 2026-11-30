---
url: /mod/pkg/add.md
---
# x pkg add

安装部署指定 package

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pkg add --prebuild](#x-pkg-add-prebuild) | 下载并迁移指定已经编译和打包好的 package |


### x pkg add --prebuild

下载并迁移指定已经编译和打包好的 package


- **使用**:

```sh
x pkg add --prebuild [OPTIONS] <#1> <#2>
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
