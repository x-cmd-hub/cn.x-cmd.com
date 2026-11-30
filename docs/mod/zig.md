---
url: /mod/zig.md
---
# x zig

zig 命令增强


::: tip
运行 `x zig help` 可以获取 zig 原生命令的 help
:::


## 例子

初始化 C 编译

```sh
x zig initcc
```

列出可用的 zig 包

```sh
x zig pm la
```

将 build.zig.zon 文件转为 YAML 格式输出

```sh
< build.zig.zon  x zig zon toyml
```

将 Zig 代码重新格式化为规范形式

```sh
x zig fmt path/to/file.zig
```

编译当前目录下的项目

```sh
x zig build
```
## 以 v0.12 为设计目标



本模块以 v0.12 版本为设计目标，并放弃对之前版本的支持。主要出于以下原因:


- 在我们的实际使用中（主要用于 lua 以及 luarocks 编译安装第三方库的场景），v0.12 版本将会解决一些 v0.11 在 macos 上编译失败的情况。
- 注意到，zig v0.11 与 v0.12 在子命令上存在接口差异。考虑到 zig 还在快速迭代当中，且当前的 zig 用户应该也会快速迁移到 v0.12 上，我们果断以 v0.12 为设计目标。
- 我们发现不少 zig 项目都直接采用 zig master 版本，而不是稳定的版本。
- zig 0.12 本身有很多新特性，详情请看 [zig pkg](/pkg/zig.md)



值得注意的是，虽然模块以 v0.12 为设计目标，但 x-cmd/pkg 仍然提供 v0.11 的下载安装，用户可正常使用:


```sh
x env use zig=v0.11.0
zig run hi.zig          # 正常使用即可
```



## 目标及当前情况



本模块还处于早期开发阶段，目前采用了 x-cmd 库对 zig 进行以下三个方面的增强:


- zig 代码可以快速部署并执行:
  - 用户只需要 `x hi.zig` 即可实现 zig 文件的运行
  - 对于 hub 的用户，可以直接使用 `x {username}:hi.zig` 运行存放在 hub 上的 zig 文件。关于 hub，请参考 [hub](https://hub.x-cmd.com)
- 采用 zig 模拟 cc 环境: `x zig initcc`
- zig 命令可视化增强:
  - `x zig zen`
  - `x zig target`



未来随着我们对 zig 的理解加深，我们会继续增强 zig 的功能，为 zig 开发者提供更好的 zig 开发体验。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | 查找常用的 zig 包 |
| [x zig zon](#x-zig-zon) | 将 build.zig.zon 文件转为 JSON/YAML 格式输出 |
| [x zig target](#x-zig-target) | 列出可用的编译目标 |
| [x zig initcc](#x-zig-initcc) | 初始化 C 编译 |
| [x zig zen](#x-zig-zen) | 打印 Zig 的 Zen 并退出 |
| [x zig help](#x-zig-help) | 打印 zig 原生命令的 help |
| [x zig build](#x-zig-build) | 从Build.zip文件中生成项目 |
| [x zig fetch](#x-zig-fetch) | 将包复制到全局缓存并打印其哈希值 |
| [x zig init](#x-zig-init) | 在当前目录初始化一个 Zig 包 |
| [x zig build-exe](#x-zig-build-exe) | 从源文件或对象文件创建可执行文件 |
| [x zig build-lib](#x-zig-build-lib) | 从源文件或对象文件创建库 |
| [x zig build-obj](#x-zig-build-obj) | 从源文件或对象文件创建对象 |
| [x zig test](#x-zig-test) | 创建并运行测试生成 |
| [x zig run](#x-zig-run) | 创建可执行文件并立即运行 |
| [x zig ast-check](#x-zig-ast-check) | 在任何设置文件中查找简单的编译错误 |
| [x zig fmt](#x-zig-fmt) | 将 Zig 源重新格式化为规范形式 |
| [x zig reduce](#x-zig-reduce) | 最大限度地减少错误报告 |
| [x zig translate-c](#x-zig-translate-c) | 将 C 代码转换为 Zig 代码 |
| [x zig ar](#x-zig-ar) | 使用 Zig 作为嵌入式存档程序 |
| [x zig cc](#x-zig-cc) | 使用 Zig 作为 C 编译器中的一个插件 |
| [x zig c++](#x-zig-c) | 使用 Zig 作为 C++ 编译器的一个插件 |
| [x zig dlltool](#x-zig-dlltool) | 在 dlltool.exe 中使用 Zig 作为下拉菜单 |
| [x zig lib](#x-zig-lib) | 使用 Zig 作为 lib.exe 中的一个 drop |
| [x zig ranlib](#x-zig-ranlib) | 使用 Zig 作为 ranlib 中的一个 drop |
| [x zig objcopy](#x-zig-objcopy) | 使用 Zig 作为放置对象 |
| [x zig rc](#x-zig-rc) | 使用 Zig 作为嵌入式 rc.exe |
| [x zig env](#x-zig-env) | 打印 lib 路径、std 路径、缓存目录和版本 |
| [x zig std](#x-zig-std) | 在浏览器中查看标准库文档 |
| [x zig libc](#x-zig-libc) | 显示本机 libc 路径文件或验证一个 |
| [x zig version](#x-zig-version) | 打印版本号并退出 |


### x zig pm

查找常用的 zig 包


- **例子**:

列出可用的 zig 包

```sh
x zig pm la
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | 列出可用的包 |
| [x zig pm ls](#x-zig-pm-ls) | 查看本地 build.zig.zon 文件的信息 |
| [x zig pm info](#x-zig-pm-info) | 查看指定包的信息 |
| [x zig pm lsv](#x-zig-pm-lsv) | 列出指定包的版本信息 |


### x zig pm la

列出可用的包


- **使用**:

```sh
x zig pm la [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-j`, `--json` | 以 JSON 格式输出 |
| `-c`, `--csv` | 以 CSV 格式输出 |
| `--app` | 交互式查看所有可用的包 |


### x zig pm ls

查看本地 build.zig.zon 文件的信息


- **使用**:

```sh
x zig pm ls
```

### x zig pm info

查看指定包的信息


- **使用**:

```sh
x zig pm info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 包的名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-j`, `--json` | 以 JSON 格式输出 |
| `-y`, `--yml` | 以 YAML 格式输出 |


### x zig pm lsv

列出指定包的版本信息


- **使用**:

```sh
x zig pm lsv
```

### x zig zon

将 build.zig.zon 文件转为 JSON/YAML 格式输出


- **例子**:

将 build.zig.zon 文件转为 YAML 格式输出

```sh
< build.zig.zon  x zig zon toyml
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | 转换成 JSON 格式 |
| [x zig zon toyml](#x-zig-zon-toyml) | 转换成 YAML 格式 |


### x zig zon tojson

转换成 JSON 格式


- **使用**:

```sh
x zig zon tojson
```

### x zig zon toyml

转换成 YAML 格式


- **使用**:

```sh
x zig zon toyml
```

### x zig target

列出可用的编译目标


- **使用**:

```sh
x zig target|targets [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--nv` | 使用交互式 UI 查看 |
| `--json` | 以 JSON 格式输出 |
| `--yml` | 以 YML 格式输出 |


### x zig initcc

初始化 C 编译


- **使用**:

```sh
x zig initcc
```

### x zig zen

打印 Zig 的 Zen 并退出


- **使用**:

```sh
x zig zen
```

### x zig help

打印 zig 原生命令的 help


- **使用**:

```sh
x zig help
```

### x zig build

从Build.zip文件中生成项目


- **使用**:

```sh
x zig build
```

### x zig fetch

将包复制到全局缓存并打印其哈希值


- **使用**:

```sh
x zig fetch|f
```

### x zig init

在当前目录初始化一个 Zig 包


- **使用**:

```sh
x zig init
```

### x zig build-exe

从源文件或对象文件创建可执行文件


- **使用**:

```sh
x zig build-exe
```

### x zig build-lib

从源文件或对象文件创建库


- **使用**:

```sh
x zig build-lib
```

### x zig build-obj

从源文件或对象文件创建对象


- **使用**:

```sh
x zig build-obj
```

### x zig test

创建并运行测试生成


- **使用**:

```sh
x zig test
```

### x zig run

创建可执行文件并立即运行


- **使用**:

```sh
x zig run
```

### x zig ast-check

在任何设置文件中查找简单的编译错误


- **使用**:

```sh
x zig ast-check
```

### x zig fmt

将 Zig 源重新格式化为规范形式


- **使用**:

```sh
x zig fmt
```

### x zig reduce

最大限度地减少错误报告


- **使用**:

```sh
x zig reduce
```

### x zig translate-c

将 C 代码转换为 Zig 代码


- **使用**:

```sh
x zig translate-c
```

### x zig ar

使用 Zig 作为嵌入式存档程序


- **使用**:

```sh
x zig ar
```

### x zig cc

使用 Zig 作为 C 编译器中的一个插件


- **使用**:

```sh
x zig cc
```

### x zig c++

使用 Zig 作为 C++ 编译器的一个插件


- **使用**:

```sh
x zig c++
```

### x zig dlltool

在 dlltool.exe 中使用 Zig 作为下拉菜单


- **使用**:

```sh
x zig dlltool
```

### x zig lib

使用 Zig 作为 lib.exe 中的一个 drop


- **使用**:

```sh
x zig lib
```

### x zig ranlib

使用 Zig 作为 ranlib 中的一个 drop


- **使用**:

```sh
x zig ranlib
```

### x zig objcopy

使用 Zig 作为放置对象


- **使用**:

```sh
x zig objcopy
```

### x zig rc

使用 Zig 作为嵌入式 rc.exe


- **使用**:

```sh
x zig rc
```

### x zig env

打印 lib 路径、std 路径、缓存目录和版本


- **使用**:

```sh
x zig env
```

### x zig std

在浏览器中查看标准库文档


- **使用**:

```sh
x zig std
```

### x zig libc

显示本机 libc 路径文件或验证一个


- **使用**:

```sh
x zig libc
```

### x zig version

打印版本号并退出


- **使用**:

```sh
x zig version
```