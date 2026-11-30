---
url: /mod/openai/--cfg.md
---
# x openai --cfg

配置管理，可管理 apikey、请求默认代理等配置


::: info
- apikey: 设置 OpenAI Key 的 API 密钥
- model: 设置 OpenAI AI 的模型
- maxtoken: 设置 GPT 的最大 token 值，非必需
- proxy: 为 API 请求设置网络代理
:::


## 例子

设置默认使用 gpt-5.1 模型

```sh
x openai --cfg model="gpt-5.1"
```

输出 openai 模块的当前配置

```sh
x openai --cfg cat
```

## 使用

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x openai --cfg cat](#x-openai-cfg-cat) | 获取当前会话设置的所有默认值 |


### x openai --cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x openai --cfg cat
```