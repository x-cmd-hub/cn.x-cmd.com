---
url: /mod/docker/refit.md
---
# x docker refit

重构指定的 Docker 镜像

## 例子

基于 alpine 镜像, 在本地创建名为 alpine-with-jq 的镜像, 该镜像构建时执行 'apk add jq' 命令

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

基于 alpine 镜像, 在本地创建名为 alpine-with-jq 的镜像, 该镜像构建时执行 prepare.sh 脚本.

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

基于 Ubuntu 镜像, 在本地创建名为 ubuntu-with-nodejs 的镜像, 该镜像构建时执行 'apt install -y nodejs' 命令

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## 使用

```sh
x docker refit
```