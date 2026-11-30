---
url: /mod/lua.md
---
# x lua

用于改善 lua 开发体验的模块，增加了开发 lua 项目需要的常用功能

## 例子

运行 lua 代码

```sh
x lua ./hi.lua
```

初始化 lua 项目

```sh
x lua init
```

安装 lua-cjson 模块（使用 luarocks）

```sh
x lua i lua-cjson
```

检查 lua 代码

```sh
x lua check ./hi.lua
```
## 介绍



`x lua` 是用于改善 lua 开发体验的模块，适用 windows,linux,macOs 等平台，补充了开发 lua 项目需要的常用功能，如初始化 lua 项目、下载安装 lua 扩展、检查 lua 代码语法格式、格式化 lua 代码。



## x lua 调用的 lua 版本



`x lua` 默认调用的是用户当前正在使用的 lua。如果用户的环境中没有 lua，`x lua` 模块将安装并调用 [x-cmd pkg 体系提供的 lua](https://x-cmd.com/pkg/lua)，即由 x-cmd 团队编译的 5.4.6 lua 。x-cmd 团队编译 lua 的流程主要参考 [LuaBinaries](https://luabinaries.sourceforge.net/) 和 [Homebrew](https://brew.sh/) 的做法，力求与 lua 社区保持一致。



## x-cmd 对 LUA_PATH 和 LUA_CPATH 的考量


1. 对 `LUA_PATH` 设定了 6 层目录，按搜索的优先级别从高到低依次为：
   - `./`: 当前执行 lua 的目录。
   - `./lua_modules/`: 当前 lua 项目的 lua modules 存放目录。
   - `$LUA_PATH_WS/`: lua workspace 目录。默认值为空，有用户指定。
   - `$HOME/.luarocks/share/lua/`: luarocks 的全局 lua modules 存放目录。
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: x-cmd lua 模块的 lua modules 存放目录。
   - `;;`: 原 LUA_PATH 默认路径。


2. 对 `LUA_CPATH` 设定了 5 层目录，按搜索的优先级别从高到低依次为：
   - `./`: 当前执行 lua 的目录。
   - `./lua_modules/`: 当前 lua 项目的 lua lib 存放目录。
   - `$LUA_PATH_WS/`: lua workspace 目录。默认值为空，有用户指定。
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: luarocks 的全局 lua lib 存放目录。
   - `usr/local/lib/lua/$LUA_version/`: 系统的 lua lib 库存放目录。


3. 对于 `.so`、`.dll` 和 `.dylib`，我们对 `LUA_CPATH` 做了额外的处理:
   - 在 linux 平台上 lua 能查找到上述 `LUA_CPATH` 设定的 5 层目录中的 `.so` 文件。
   - 在 MacOS 平台上 lua 能查找到上述 `LUA_CPATH` 设定的 5 层目录中的 `.so` 和 `.dylib` 文件。
   - 在 windows 平台上 lua 能查找到上述 `LUA_CPATH` 设定的 5 层目录中的 `.dll` 文件。



## x lua 的开发进度



x-cmd 团队对 `x lua` 模块的开发处于初级阶段，我们还在不断的探索更好的方案。目前新增的功能实现（如初始化 lua 项目、下载安装 lua 模块、检查 lua 代码语法格式）主要依赖 `x luarocks` 模块和第三方 lua 扩展。

## 使用

```sh
x lua [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | lua 脚本 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | 运行 lua 解释器 |
| [x lua --luac](#x-lua-luac) | 编译 lua 代码 |
| [x lua init](#x-lua-init) | 初始化 lua 项目 |
| [x lua install](#x-lua-install) | 安装 Lua 模块（使用 luarocks） |
| [x lua check](#x-lua-check) | 检查 lua 代码语法格式 |
| [x lua format](#x-lua-format) | 格式化 lua 代码 |
| [x lua static](#x-lua-static) | 将 lua 代码编译为单个二进制文件 |


### x lua --exec

运行 lua 解释器


- **使用**:

```sh
x lua --exec|run <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | lua 脚本 |


### x lua --luac

编译 lua 代码


- **使用**:

```sh
x lua --luac|c <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | lua 脚本 |


### x lua init

初始化 lua 项目


- **使用**:

```sh
x lua init
```

### x lua install

安装 Lua 模块（使用 luarocks）


- **使用**:

```sh
x lua install|i <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Lua 模块 |


### x lua check

检查 lua 代码语法格式


- **使用**:

```sh
x lua check <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | lua 脚本 |


### x lua format

格式化 lua 代码


- **使用**:

```sh
x lua format <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | lua 脚本 |


### x lua static

将 lua 代码编译为单个二进制文件


- **使用**:

```sh
x lua static <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | lua 脚本 |
