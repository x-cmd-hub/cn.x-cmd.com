---
url: /mod/docker/image.md
---
# x docker image

管理镜像

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | 列出镜像 |
| [x docker image exist](#x-docker-image-exist) | 判断指定的镜像是否存在 |
| [x docker image id](#x-docker-image-id) | 获取指定镜像的镜像 ID |
| [x docker image lsid](#x-docker-image-lsid) | 列出本地所有镜像的镜像 ID |


### x docker image ls

列出镜像


- **使用**:

```sh
x docker image|img ls
```

### x docker image exist

判断指定的镜像是否存在


- **例子**:

判断是否存在名为 alpine 且标签为 latest 的镜像

```sh
x docker image exist alpine:latest
```

- **使用**:

```sh
x docker image|img exist <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像名称（如 alpine:latest）。若未指定标签，默认为 latest。 |


### x docker image id

获取指定镜像的镜像 ID


- **例子**:

获取镜像 alpine:latest 的 ID

```sh
x docker image id alpine:latest
```

- **使用**:

```sh
x docker image|img id <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像名称（如 alpine:latest）。若未指定标签，默认为 latest。 |


### x docker image lsid

列出本地所有镜像的镜像 ID


- **使用**:

```sh
x docker image|img lsid
```