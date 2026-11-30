---
url: /mod/openai/--cur.md
---
# x openai --cur

当前会话默认值管理


::: info
- apikey: 设置 GPT 的 API 密钥
- model: 设置 GPT 的模型
- maxtoken: 设置 GPT 的最大 token 值
- proxy: 为 API 请求设置网络代理
:::


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openai --cur set](#x-openai-cur-set) | 设置 OpenAI 配置 |


### x openai --cur set

设置 OpenAI 配置


- **使用**:

```sh
x openai --cur set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x openai --cur set apikey=](#x-openai-cur-set-apikey) | 私人令牌 |
| [x openai --cur set model=](#x-openai-cur-set-model) | 模型选择 |
| [x openai --cur set proxy=](#x-openai-cur-set-proxy) | 代理配置 |
| [x openai --cur set maxtoken=](#x-openai-cur-set-maxtoken) | 最大 token 值，非必需 |
| [x openai --cur set endpoint=](#x-openai-cur-set-endpoint) | 设置 endpoint 信息的值 |


### x openai --cur set apikey=

私人令牌


- **使用**:

```sh
x openai --cur set apikey=
```

### x openai --cur set model=

模型选择


- **使用**:

```sh
x openai --cur set model=
```

### x openai --cur set proxy=

代理配置


- **使用**:

```sh
x openai --cur set proxy=
```

### x openai --cur set maxtoken=

最大 token 值，非必需


- **使用**:

```sh
x openai --cur set maxtoken=
```

### x openai --cur set endpoint=

设置 endpoint 信息的值


- **使用**:

```sh
x openai --cur set endpoint=
```