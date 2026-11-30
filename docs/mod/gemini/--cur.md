---
url: /mod/gemini/--cur.md
---
# x gemini --cur

当前会话默认值管理


::: info
- apikey: 设置 Gemini Key 的 API 密钥
- model: 设置 Gemini AI 的模型
- endpoint: 设置端点，非必需
- proxy: 为 API 请求设置网络代理
:::


## 使用

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |


### x gemini --cur clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x gemini --cur clear
```