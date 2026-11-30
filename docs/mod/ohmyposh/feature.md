---
url: /mod/ohmyposh/feature.md
---
# x ohmyposh feature

管理当前主题的 feature 功能

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | 设置全局的主题 feature，如果不指定 terminal 环境，则更改的是默认 terminal 环境的值 |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | 查看全局的 feature 配置文件 |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | 获取当前环境中指定 feature 的值 |


### x ohmyposh feature use

设置全局的主题 feature，如果不指定 terminal 环境，则更改的是默认 terminal 环境的值


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | 加载默认的 zsh 插件 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

加载默认的 zsh 插件 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **使用**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

查看全局的 feature 配置文件


- **使用**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

获取当前环境中指定 feature 的值


- **使用**:

```sh
x ohmyposh feature get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 特性<br>`zshplugin` |
