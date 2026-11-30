---
url: /mod/kimi/--cfg.md
---
# x kimi --cfg

配置管理，可管理 apikey、请求默认代理等配置

## 例子

输出 kimi 模块的当前配置

```sh
x kimi --cfg cat
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | 输出配置项 |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | 私人令牌 |
| [x kimi --cfg model=](#x-kimi-cfg-model) | 模型选择（默认 kimi-for-code） |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | 最大 token 值，非必需 |
| [x kimi --cfg set](#x-kimi-cfg-set) | 设置 kimi code 配置 |


### x kimi --cfg cat

输出配置项


- **使用**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

私人令牌


- **使用**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

模型选择（默认 kimi-for-code）


- **使用**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

最大 token 值，非必需


- **使用**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

设置 kimi code 配置


- **使用**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | 模型选择（默认 kimi-for-code） |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | 最大 token 值，非必需 |


### x kimi --cfg set apikey=

apikey


- **使用**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

模型选择（默认 kimi-for-code）


- **使用**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

最大 token 值，非必需


- **使用**:

```sh
x kimi --cfg|cfg set maxtoken=
```