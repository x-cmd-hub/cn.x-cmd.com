---
url: /mod/docker/cfg.md
---
# x docker cfg

管理与 docker 模块相关的配置文件和偏好设置

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | 清除当前会话的所有默认值，并恢复为配置文件中的默认值 |
| [x docker cfg cat](#x-docker-cfg-cat) | 显示当前会话中所有默认值 |
| [x docker cfg set](#x-docker-cfg-set) | 设置 docker 模块使用的会话默认值 |


### x docker cfg clear

清除当前会话的所有默认值，并恢复为配置文件中的默认值


- **使用**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

显示当前会话中所有默认值


- **使用**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

设置 docker 模块使用的会话默认值


- **使用**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | 在镜像重建期间使用中国镜像源（enable 或 disable） |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | snap 模式默认使用的镜像名称 |


### x docker cfg set refitcnmirror=

在镜像重建期间使用中国镜像源（enable 或 disable）


- **使用**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

snap 模式默认使用的镜像名称


- **使用**:

```sh
x docker cfg|--cfg set snapdefault=
```