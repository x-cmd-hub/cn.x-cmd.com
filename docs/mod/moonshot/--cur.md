---
url: /mod/moonshot/--cur.md
---
# x moonshot --cur

当前会话默认值管理


::: info
- apikey: 设置 moonshot Key 的 API 密钥
- model: 设置 moonshot AI 的模型
- endpoint: 设置端点，非必需
- proxy: 为 API 请求设置网络代理
:::


## 使用

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | 罗列当前会话设置的所有默认值 |


### x moonshot --cur clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

罗列当前会话设置的所有默认值


- **使用**:

```sh
x moonshot --cur ls
```