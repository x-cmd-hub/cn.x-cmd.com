---
url: /mod/moonshot/--cfg.md
---
# x moonshot --cfg

配置管理，可管理 apikey、请求默认代理等配置

## 例子

设置默认使用 kimi-k2-0711-preview  模型

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

输出 moonshot 模块的当前配置

```sh
x moonshot --cfg cat
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | 输出配置项 |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | 私人令牌 |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | 模型选择（默认 kimi-latest） |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | 最大 token 值，非必需 |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | 设置 moonshot 配置 |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | 删除指定配置项 |


### x moonshot --cfg cat

输出配置项


- **使用**:

```sh
x moonshot --cfg|cfg cat
```

### x moonshot --cfg apikey=

私人令牌


- **使用**:

```sh
x moonshot --cfg|cfg apikey=
```

### x moonshot --cfg model=

模型选择（默认 kimi-latest）


- **使用**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

最大 token 值，非必需


- **使用**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

设置 moonshot 配置


- **使用**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | apikey |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | 模型选择（默认 kimi-latest） |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | 最大 token 值，非必需 |


### x moonshot --cfg set apikey=

apikey


- **使用**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

模型选择（默认 kimi-latest）


- **使用**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

最大 token 值，非必需


- **使用**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

删除指定配置项


- **使用**:

```sh
x moonshot --cfg|cfg rm
```