---
url: /mod/bwh/current.md
---
# x bwh current

查看或修改当前 VPS 配置。

## 例子

设置当前环境的 VEID。这将更改后续命令将影响的 VPS。

```sh
x bwh current set veid=<new_veid>
```

将当前 VPS 配置（配置文件路径、配置文件名、VEID、API 密钥和代理设置）打印到控制台。

```sh
x bwh current print
```

获取当前 VPS 配置文件的路径并将其赋值给变量 `x_`。

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

获取当前选择的 VPS 的 VEID。

```sh
x bwh current getor veid
```

设置当前 VPS 的 API 密钥。

```sh
x bwh current import apikey:=<API KEY>
```

清除当前 VPS 配置变量。

```sh
x bwh current clear
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | 设置当前 VPS 字段的值，用变量存放在当前环境，可以一次设置多个字段。 |
| [x bwh current ls](#x-bwh-current-ls) | 列出当前 VPS 所有的字段对应的值 |
| [x bwh current lsi](#x-bwh-current-lsi) | 列出当前 VPS 所有的字段以及对应的环境变量 |
| [x bwh current get](#x-bwh-current-get) | 获取当前 VPS 对应字段的值，然后输出到 stdout |
| [x bwh current get_](#x-bwh-current-get) | 获取当前 VPS 对应配置文件字段的值，然后赋值给指定变量 `x_`。 |
| [x bwh current getor](#x-bwh-current-getor) | 获取当前 VPS 对应字段的值，没有的话取默认值，然后输出到 stdout |
| [x bwh current print](#x-bwh-current-print) | 展现当前 VPS 的指定参数信息。 |
| [x bwh current import](#x-bwh-current-import) | 获取当前 VPS 对应字段的值，然后赋值给对应的变量，可以一次赋值多个变量 |
| [x bwh current clear](#x-bwh-current-clear) | 清除指定 config yml 文件，空使用 default config |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

设置当前 VPS 字段的值，用变量存放在当前环境，可以一次设置多个字段。


- **使用**:

```sh
x bwh current set
```

### x bwh current ls

列出当前 VPS 所有的字段对应的值


- **使用**:

```sh
x bwh current ls
```

### x bwh current lsi

列出当前 VPS 所有的字段以及对应的环境变量


- **使用**:

```sh
x bwh current lsi
```

### x bwh current get

获取当前 VPS 对应字段的值，然后输出到 stdout


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | 查看当前 VPS 的 VEID |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | 查看当前 VPS 的 API Key |
| [x bwh current get config](#x-bwh-current-get-config) | 获取当前 VPS 的配置文件的路径 |
| [x bwh current get profile](#x-bwh-current-get-profile) | 查看当前 VPS 环境的配置文件 name 字段的值 |


### x bwh current get veid

查看当前 VPS 的 VEID


- **使用**:

```sh
x bwh current get veid
```

### x bwh current get apikey

查看当前 VPS 的 API Key


- **使用**:

```sh
x bwh current get apikey
```

### x bwh current get config

获取当前 VPS 的配置文件的路径


- **使用**:

```sh
x bwh current get config
```

### x bwh current get profile

查看当前 VPS 环境的配置文件 name 字段的值


- **使用**:

```sh
x bwh current get profile
```

### x bwh current get_

获取当前 VPS 对应配置文件字段的值，然后赋值给指定变量 `x_`。


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | 查看当前 VPS 的配置文件的路径 |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | 查看当前 VPS 环境的配置文件 name 字段的值 |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | 查看当前 VPS 的 VEID |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | 查看当前 VPS 的 API Key |


### x bwh current get_ config

查看当前 VPS 的配置文件的路径


- **使用**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

查看当前 VPS 环境的配置文件 name 字段的值


- **使用**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

查看当前 VPS 的 VEID


- **使用**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

查看当前 VPS 的 API Key


- **使用**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

获取当前 VPS 对应字段的值，没有的话取默认值，然后输出到 stdout


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | 获取当前 VPS 的 VEID 字段的值，然后输出到 stdout |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | 获取当前 VPS 的 API Key 字段的值,然后输出到 stdout |
| [x bwh current getor config](#x-bwh-current-getor-config) | 获取当前 VPS 的配置文件的路径,然后输出到 stdout |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | 获取当前 VPS 环境的配置文件 name 字段的值,然后输出到 stdout |


### x bwh current getor veid

获取当前 VPS 的 VEID 字段的值，然后输出到 stdout


- **使用**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

获取当前 VPS 的 API Key 字段的值,然后输出到 stdout


- **使用**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

获取当前 VPS 的配置文件的路径,然后输出到 stdout


- **使用**:

```sh
x bwh current getor config
```

### x bwh current getor profile

获取当前 VPS 环境的配置文件 name 字段的值,然后输出到 stdout


- **使用**:

```sh
x bwh current getor profile
```

### x bwh current print

展现当前 VPS 的指定参数信息。


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | 展现当前 VPS 的配置信息文件 |
| [x bwh current print profile](#x-bwh-current-print-profile) | 展现当前 VPS 环境的配置文件 |
| [x bwh current print veid](#x-bwh-current-print-veid) | 展现当前 VPS 的 VEID |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | 展现当前 VPS 的 API Key |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | 展现当前 VPS 的代理信息 |


### x bwh current print config

展现当前 VPS 的配置信息文件


- **使用**:

```sh
x bwh current print config
```

### x bwh current print profile

展现当前 VPS 环境的配置文件


- **使用**:

```sh
x bwh current print profile
```

### x bwh current print veid

展现当前 VPS 的 VEID


- **使用**:

```sh
x bwh current print veid
```

### x bwh current print apikey

展现当前 VPS 的 API Key


- **使用**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

展现当前 VPS 的代理信息


- **使用**:

```sh
x bwh current print proxy
```

### x bwh current import

获取当前 VPS 对应字段的值，然后赋值给对应的变量，可以一次赋值多个变量


- **使用**:

```sh
x bwh current import
```

### x bwh current clear

清除指定 config yml 文件，空使用 default config


- **使用**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **使用**:

```sh
x bwh current let
```