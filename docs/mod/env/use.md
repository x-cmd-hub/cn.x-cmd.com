---
url: /mod/env/use.md
---
# x env use

将指定包添加到用户环境。底层调用 `x pkg use`。

## 例子

设置在用户环境中使用 node

```sh
x env use node
```

设置在用户环境中使用 1.17.13版本的 go、pypy3.9-v7.3.9 版本的 python 和 v18.12.0版本的 node

```sh
x env use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

将用户环境中设置的所有包升级到 default 版本

```sh
x env use --upgrade --all
```

将用户环境中设置的 jq、yq 和 fzf 软件包升级到 default 版本

```sh
x env use --upgrade jq yq fzf
```

## 使用

```sh
x env use [OPTIONS] [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | pkg 应用及其版本，格式：&lt;软件包名&gt;[=&lt;版本号&gt;] |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x env use --upgrade](#x-env-use-upgrade) | 升级全局环境中设置的指定包的版本，默认升级到 'default' 版本 |


### x env use --upgrade

升级全局环境中设置的指定包的版本，默认升级到 'default' 版本


- **例子**:

将用户环境中设置的所有包升级到 default 版本

```sh
x env use --upgrade --all
```

将用户环境中设置的 jq、yq 和 fzf 软件包升级到 default 版本

```sh
x env use --upgrade jq yq fzf
```

- **使用**:

```sh
x env use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | pkg 应用及其版本，格式：&lt;软件包名&gt;[=&lt;要升级的版本号&gt;] |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x env use --upgrade --all](#x-env-use-upgrade-all) | 升级全局环境中设置的所有包的版本 |


### x env use --upgrade --all

升级全局环境中设置的所有包的版本


- **使用**:

```sh
x env use --upgrade --all
```