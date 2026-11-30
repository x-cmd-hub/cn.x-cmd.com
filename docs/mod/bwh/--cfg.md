---
url: /mod/bwh/--cfg.md
---
# x bwh --cfg

管理配置文件。


::: warning
如果使用了 x bwh --cfg load 命令加载相关文件内容后，在当前终端环境则不能使用 x bwh --cfg cat 命令查看文件内容。
:::


## 例子

设置配置文件中配置项 veid 的值为 1234567，apikey 的值为 private_XXXXXXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

获取文件名为 X 的 profile 文件中 veid 的值，然后输出到 stdout

```sh
x bwh --cfg get --profile X veid
```

获取config yml 文件对应字段的值，然后赋值给对应变量并输出到 stdout

```sh
x bwh --cfg var veid=veid && echo $veid
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | 再次设定 VEID 和 API KEY 的值 |
| [x bwh --cfg load](#x-bwh-cfg-load) | 加载指定 config yml 文件生成对应前缀的变量，为空时使用默认 config |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | 取消加载指定 config yml 文件生成对应前缀的变量 |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | 重新加载指定 config yml 文件生成对应前缀的变量，为空时使用默认 config |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | 判断带有指定变量前缀的变量是否已经加载 |
| [x bwh --cfg current](#x-bwh-cfg-current) | 查看当前的配置文件信息 |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | 移除配置文件 |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | 读取并显示配置文件 |
| [x bwh --cfg set](#x-bwh-cfg-set) | 设置配置文件中配置项 veid 和 apikey 对应的值 |
| [x bwh --cfg get](#x-bwh-cfg-get) | 获取配置文件的配置信息 |
| [x bwh --cfg var](#x-bwh-cfg-var) | 设置配置文件的变量 |


### x bwh --cfg init

再次设定 VEID 和 API KEY 的值


- **例子**:

再次设定 VEID 和 API KEY 的值

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **使用**:

```sh
x bwh --cfg init <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

加载指定 config yml 文件生成对应前缀的变量，为空时使用默认 config


- **例子**:

加载指定 config yml 文件

```sh
x bwh --cfg load <config yml file>
```

- **使用**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

取消加载指定 config yml 文件生成对应前缀的变量


- **例子**:

取消加载指定 config yml 文件

```sh
x bwh --cfg unload <config yml file>
```

- **使用**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

重新加载指定 config yml 文件生成对应前缀的变量，为空时使用默认 config


- **例子**:

重新加载指定 config yml 文件

```sh
x bwh --cfg reload <config yml file>
```

- **使用**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

判断带有指定变量前缀的变量是否已经加载


- **使用**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

查看当前的配置文件信息


- **使用**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

移除配置文件


- **例子**:

移除名称为 test 配置文件信息

```sh
x bwh --cfg rm --profile test
```

- **使用**:

```sh
x bwh --cfg rm <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

读取并显示配置文件


- **例子**:

读取并显示配置文件名称为 demo_config.yml 的内容

```sh
x bwh --cfg cat --config demo_config.yml
```

- **使用**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

设置配置文件中配置项 veid 和 apikey 对应的值


- **例子**:

设置配置文件中配置项 veid 的值为 1234567 和 apikey 的值为 private_XXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **使用**:

```sh
x bwh --cfg set <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

获取配置文件的配置信息


- **例子**:

获取配置文件名称为 test 的 veid 的值

```sh
x bwh --cfg get --profile test veid
```

- **使用**:

```sh
x bwh --cfg get <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

设置配置文件的变量


- **例子**:

设置配置文件 veid 变量的值为 veid 的值并打印到标准输出 veid 的值

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **使用**:

```sh
x bwh --cfg var <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` |  |
