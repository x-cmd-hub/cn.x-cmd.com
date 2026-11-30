---
url: /mod/gh/art.md
---
# x gh art

`x gh action artifact` 的简写别名

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | 交互式表格显示所有者的构建产物 |
| [x gh art ll](#x-gh-art-ll) | 罗列仓库的构建产物 |
| [x gh art info](#x-gh-art-info) | 获取输出构建产物的详细信息 |
| [x gh art rm](#x-gh-art-rm) | 删除仓库的构建产物 |
| [x gh art download](#x-gh-art-download) | 下载仓库的构建产物 |


### x gh art ls

交互式表格显示所有者的构建产物


- **例子**:

交互式界面显示工作流信息

```sh
x gh action artifact ls -r x-cmd/xx
```

- **使用**:

```sh
x gh art ls
```

### x gh art ll

罗列仓库的构建产物


- **例子**:

终端表格显示工作流信息

```sh
x gh action artifact ll -r x-cmd/xx
```

- **使用**:

```sh
x gh art ll
```

### x gh art info

获取输出构建产物的详细信息


- **例子**:

获取 x-cmd/xx 仓库， 工作流 ID 为 1587823767 的构建产物的详细信息

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **使用**:

```sh
x gh art info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 构建产物 ID (可通过 `x gh action artifact ls` 获取) |


### x gh art rm

删除仓库的构建产物


- **例子**:

删除 x-cmd/xx 仓库， 工作流 ID 为 1587823767 的构建产物

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **使用**:

```sh
x gh art rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 构建产物 ID (可通过 `x gh action artifact ls` 获取) |


### x gh art download

下载仓库的构建产物


- **例子**:

从 x-cmd/xx 仓库中 下载工作流为 1587823767 的构建产物

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

从 x-cmd/xx 仓库中 下载工作流为 1587823767 的构建产物到当前路径中

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **使用**:

```sh
x gh art download|install <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 构建产物 ID (可通过 `x gh action artifact ls` 获取) |
