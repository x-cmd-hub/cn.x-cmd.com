---
url: /mod/llmf/--cur.md
---
# x llmf --cur

当前会话默认值管理（临时覆盖，不持久化）

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x llmf --cur set](#x-llmf-cur-set) | 设置当前会话的默认值 |


### x llmf --cur set

设置当前会话的默认值


- **使用**:

```sh
x llmf --cur set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x llmf --cur set model=](#x-llmf-cur-set-model) | 设置默认模型 |
| [x llmf --cur set endpoint=](#x-llmf-cur-set-endpoint) | 设置 API 端点 |


### x llmf --cur set model=

设置默认模型


- **使用**:

```sh
x llmf --cur set model=
```

### x llmf --cur set endpoint=

设置 API 端点


- **使用**:

```sh
x llmf --cur set endpoint=
```