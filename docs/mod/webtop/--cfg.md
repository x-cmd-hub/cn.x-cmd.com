---
url: /mod/webtop/--cfg.md
---
# x webtop --cfg

配置管理

## 例子

配置默认使用的 ubuntu 系统环境和 kde 桌面环境

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

查看所有配置项

```sh
x webtop --cfg cat
```

## 使用

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | 输出配置项 |
| [x webtop --cfg set](#x-webtop-cfg-set) | 设置 webtop 容器的启动配置 |
| [x webtop --cfg get](#x-webtop-cfg-get) | 输出 webtop 配置 |


### x webtop --cfg cat

输出配置项


- **使用**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

设置 webtop 容器的启动配置


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | 系统环境 |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | 桌面环境 |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | 时区 |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | 区域（用于控制默认语言） |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | HTTP 基本身份验证用户名（默认为 abc） |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | HTTP 基本身份验证密码（默认为 abc。如果未设置，则不会进行身份验证） |


### x webtop --cfg set os=

系统环境


- **使用**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

桌面环境


- **使用**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

时区


- **使用**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

区域（用于控制默认语言）


- **使用**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

HTTP 基本身份验证用户名（默认为 abc）


- **使用**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

HTTP 基本身份验证密码（默认为 abc。如果未设置，则不会进行身份验证）


- **使用**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

输出 webtop 配置


- **使用**:

```sh
x webtop --cfg|cfg get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 配置名<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
