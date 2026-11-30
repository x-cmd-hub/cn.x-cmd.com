---
url: /mod/termux/pkg.md
---
# x termux pkg

Termux pkg 命令的增强版

## 例子

交互式搜索并选择需要安装的应用，等同于 x termux pkg --fz 命令

```sh
x termux pkg
```

使用 termux pkg 安装 vim

```sh
x termux pkg install vim
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | 管理并切换软件源；等同于 termux-change-repo 命令 |
| [x termux pkg snap](#x-termux-pkg-snap) | 在 Termux 中自动安装缺失的工具包并执行目标命令，适合临时调用未预装命令的场景，免去手动安装步骤。 |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | 从 apt 缓存中删除所有过时的软件包 |
| [x termux pkg clean](#x-termux-pkg-clean) | 清空 apt 缓存中的所有软件包 |
| [x termux pkg files](#x-termux-pkg-files) | 显示软件包安装的所有文件 |
| [x termux pkg install](#x-termux-pkg-install) | 安装指定的软件包 |
| [x termux pkg list-all](#x-termux-pkg-list-all) | 列出仓库中所有可用软件包 |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | 列出已安装的软件包 |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | 重新安装已安装的软件包，并更新为最新版本 |
| [x termux pkg search](#x-termux-pkg-search) | 根据查询条件搜索软件包，例如名称或描述 |
| [x termux pkg show](#x-termux-pkg-show) | 显示基本元信息，如依赖关系 |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | 卸载指定的软件包，保留配置文件 |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | 将所有已安装的软件包升级到最新版本 |
| [x termux pkg update](#x-termux-pkg-update) | 从配置的仓库中更新 apt 数据库 |
| [x termux pkg help](#x-termux-pkg-help) | 打印 pkg 命令的帮助信息 |


### x termux pkg mirror

管理并切换软件源；等同于 termux-change-repo 命令


- **使用**:

```sh
x termux pkg mirror
```

### x termux pkg snap

在 Termux 中自动安装缺失的工具包并执行目标命令，适合临时调用未预装命令的场景，免去手动安装步骤。


- **使用**:

```sh
x termux pkg snap <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标命令 |


### x termux pkg autoclean

从 apt 缓存中删除所有过时的软件包


- **使用**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

清空 apt 缓存中的所有软件包


- **使用**:

```sh
x termux pkg clean
```

### x termux pkg files

显示软件包安装的所有文件


- **使用**:

```sh
x termux pkg files <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包 |


### x termux pkg install

安装指定的软件包


- **使用**:

```sh
x termux pkg install|i <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包 |


### x termux pkg list-all

列出仓库中所有可用软件包


- **使用**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

列出已安装的软件包


- **使用**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

重新安装已安装的软件包，并更新为最新版本


- **使用**:

```sh
x termux pkg reinstall <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包 |


### x termux pkg search

根据查询条件搜索软件包，例如名称或描述


- **使用**:

```sh
x termux pkg search <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 查询条件 |


### x termux pkg show

显示基本元信息，如依赖关系


- **使用**:

```sh
x termux pkg show <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包 |


### x termux pkg uninstall

卸载指定的软件包，保留配置文件


- **使用**:

```sh
x termux pkg uninstall <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件包 |


### x termux pkg upgrade

将所有已安装的软件包升级到最新版本


- **使用**:

```sh
x termux pkg upgrade
```

### x termux pkg update

从配置的仓库中更新 apt 数据库


- **使用**:

```sh
x termux pkg update
```

### x termux pkg help

打印 pkg 命令的帮助信息


- **使用**:

```sh
x termux pkg help
```