---
url: /mod/env/upgrade.md
---
# x env upgrade

升级用户环境中的指定包到 'default' 版本。底层调用 `x pkg upgrade`。

## 例子

将用户环境中设置的所有包升级到 default 版本

```sh
x env upgrade --all
```

将用户环境中设置的 jq、yq 和 fzf 软件包升级到 default 版本

```sh
x env upgrade jq yq fzf
```

## 使用

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | pkg 应用及其版本，格式：&lt;软件包名&gt;[=&lt;要升级的版本号&gt;] |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 标识名，默认 X |
| `--sphereroot` |  | sphere root 路径，默认 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系统以及 CPU 架构，格式为 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定则采用当前环境的系统以及 CPU 架构 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x env upgrade --all](#x-env-upgrade-all) | 升级全局环境中设置的所有包的版本 |


### x env upgrade --all

升级全局环境中设置的所有包的版本


- **使用**:

```sh
x env upgrade --all
```