---
url: /mod/pkg/path.md
---
# x pkg path

将包的 bin 目录路径加入当前环境的 PATH，仅在当前 shell 会话中启用该包

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | 将指定 pkg 包注册到当前环境中 |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | 将指定 pkg 包从当前环境中注销 |
| [x pkg path add](#x-pkg-path-add) | 将指定 pkg 包注册到当前环境中 |
| [x pkg path rm](#x-pkg-path-rm) | 将指定 pkg 包从当前环境中注销 |


### x pkg path --activate

将指定 pkg 包注册到当前环境中


- **使用**:

```sh
x pkg path --activate [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |


### x pkg path --deactivate

将指定 pkg 包从当前环境中注销


- **使用**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |


### x pkg path add

将指定 pkg 包注册到当前环境中


- **使用**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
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


### x pkg path rm

将指定 pkg 包从当前环境中注销


- **使用**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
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
