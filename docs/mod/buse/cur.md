---
url: /mod/buse/cur.md
---
# x buse cur

管理 buse 模块的当前会话默认值

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x buse cur set](#x-buse-cur-set) | 设置 buse 模块使用的会话默认值 |


### x buse cur set

设置 buse 模块使用的会话默认值


- **使用**:

```sh
x buse cur|--cur set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x buse cur set model=](#x-buse-cur-set-model) | 指定要使用的模型 |
| [x buse cur set headless=](#x-buse-cur-set-headless) | 启用或禁用浏览器无头模式 |
| [x buse cur set mcp=](#x-buse-cur-set-mcp) | 启用或禁用 MCP 服务模式 |


### x buse cur set model=

指定要使用的模型


- **使用**:

```sh
x buse cur|--cur set model=
```

### x buse cur set headless=

启用或禁用浏览器无头模式


- **使用**:

```sh
x buse cur|--cur set headless=
```

### x buse cur set mcp=

启用或禁用 MCP 服务模式


- **使用**:

```sh
x buse cur|--cur set mcp=
```