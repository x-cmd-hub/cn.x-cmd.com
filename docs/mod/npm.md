---
url: /mod/npm.md
---
# x npm

Node 包管理器


::: info 继承 'npm' 子命令，选项参数与指令
可查看 https://docs.npmjs.com 官网了解

可通过 `x npm help` 命令查看更多信息
:::


## 使用

```sh
x npm [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `npm` 命令和参数 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | DuckDuckGo 搜索 npm 相关的信息 |
| [x npm ddgoai](#x-npm-ddgoai) | 使用 DuckDuckGo 和 AI 模块总结 npm 的相关内容列表 |
| [x npm install](#x-npm-install) | 安装 npm 包及其依赖 |


### x npm ddgo

DuckDuckGo 搜索 npm 相关的信息


- **例子**:

DuckDuckGo 搜索生成 changelog 的 npm 软件包相关内容

```sh
x npm : gen changelong package
```

- **使用**:

```sh
x npm ddgo|: <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 搜索词 |


### x npm ddgoai

使用 DuckDuckGo 和 AI 模块总结 npm 的相关内容列表


- **例子**:

使用 ddgo 与 ai 模块总结关于 npm 的 git hooks 工具内容列表

```sh
x npm :: git hooks tool
```

- **使用**:

```sh
x npm ddgoai|:: <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标关键词 |


### x npm install

安装 npm 包及其依赖


- **使用**:

```sh
x npm install|i [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--nv` | 开启 npm 依赖交互选择 |
