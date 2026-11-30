---
url: /mod/buse/cfg.md
---
# x buse cfg

管理与 buse 模块相关的配置文件和偏好设置

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | 清除当前会话的所有默认值，并恢复为配置文件中的默认值 |
| [x buse cfg cat](#x-buse-cfg-cat) | 显示当前会话中所有默认值 |
| [x buse cfg set](#x-buse-cfg-set) | 设置 buse 模块使用的会话默认值 |


### x buse cfg clear

清除当前会话的所有默认值，并恢复为配置文件中的默认值


- **使用**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

显示当前会话中所有默认值


- **使用**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

设置 buse 模块使用的会话默认值


- **使用**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | 指定要使用的模型 |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | 启用或禁用浏览器无头模式 |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | 启用或禁用 MCP 服务模式 |


### x buse cfg set model=

指定要使用的模型


- **使用**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

启用或禁用浏览器无头模式


- **使用**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

启用或禁用 MCP 服务模式


- **使用**:

```sh
x buse cfg|--cfg set mcp=
```