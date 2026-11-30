---
url: /mod/webtop/image.md
---
# x webtop image

管理 webtop 镜像

## 例子

列出本地所有的 webtop 镜像

```sh
x webtop img ls
```

拉取 webtop 的 ubuntu-kde 镜像

```sh
x webtop img pull ubuntu-kde
```

删除 webtop 的 ubuntu-kde 镜像

```sh
x webtop img rm ubuntu-kde
```

使用脚本修整 ubuntu-kde 镜像（修整后的镜像以 custom 为后缀标识）

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | 列出 webtop 镜像 |
| [x webtop image pull](#x-webtop-image-pull) | 拉取 webtop 镜像 |
| [x webtop image rm](#x-webtop-image-rm) | 删除 webtop 镜像 |
| [x webtop image refit](#x-webtop-image-refit) | 修整指定的 webtop 镜像，如安装指定字体等 |


### x webtop image ls

列出 webtop 镜像


- **使用**:

```sh
x webtop image|img ls
```

### x webtop image pull

拉取 webtop 镜像


- **例子**:

拉取 webtop 的 ubuntu-kde 镜像

```sh
x webtop image pull ubuntu-kde
```

- **使用**:

```sh
x webtop image|img pull <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | webtop 镜像 |


### x webtop image rm

删除 webtop 镜像


- **例子**:

删除 webtop 的 ubuntu-kde 镜像

```sh
x webtop image rm ubuntu-kde
```

- **使用**:

```sh
x webtop image|img rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | webtop 镜像 |


### x webtop image refit

修整指定的 webtop 镜像，如安装指定字体等


- **例子**:

使用 agent.sh 脚本修整 ubuntu-kde 镜像并以 agent 为镜像名后缀标识

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **使用**:

```sh
x webtop image|img refit <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | webtop 镜像 |
| `#2` | 自定义标识符 |
