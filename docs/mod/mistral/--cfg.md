---
url: /mod/mistral/--cfg.md
---
# x mistral --cfg

配置管理，可管理 apikey、请求默认代理等配置

## 例子

设置默认使用 mistral-small 模型

```sh
x mistral --cfg model="mistral-small"
```

输出 mistral 模块的当前配置

```sh
x mistral --cfg cat
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | 输出配置项 |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | 私人令牌 |
| [x mistral --cfg model=](#x-mistral-cfg-model) | 模型选择（默认 mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | 最大 token 值，非必需 |
| [x mistral --cfg set](#x-mistral-cfg-set) | 设置 mistral 配置 |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | 删除指定配置项 |


### x mistral --cfg cat

输出配置项


- **使用**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

私人令牌


- **使用**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

模型选择（默认 mistral-pro）


- **使用**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

最大 token 值，非必需


- **使用**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

设置 mistral 配置


- **使用**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | 模型选择（默认 mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | 最大 token 值，非必需 |


### x mistral --cfg set apikey=

apikey


- **使用**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

模型选择（默认 mistral-pro）


- **使用**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

最大 token 值，非必需


- **使用**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

删除指定配置项


- **使用**:

```sh
x mistral --cfg rm
```