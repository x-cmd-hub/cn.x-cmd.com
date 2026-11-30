---
url: /mod/docker/fz.md
---
# x docker fz

基于 fzf 的交互式 Docker 管理界面，支持容器与镜像的快速选择与操作


::: tip
- ctrl-w：切换预览窗口是否换行
- ctrl-r：切换预览窗口大小或隐藏
- ctrl-s/tab：切换视图（镜像/容器）
- enter：打开操作菜单
:::


## 例子

打开交互式界面，浏览并操作正在运行的容器

```sh
x docker fz
```

打开交互式界面，查看本地镜像并执行删除、运行等操作

```sh
x docker fz img
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | 交互式浏览和选择本地 Docker 镜像，可用于后续操作如运行或删除 |
| [x docker fz ps](#x-docker-fz-ps) | 交互式列出正在运行的容器，可执行常见操作如进入、停止、查看详情等 |


### x docker fz img

交互式浏览和选择本地 Docker 镜像，可用于后续操作如运行或删除


- **使用**:

```sh
x docker fz img
```

### x docker fz ps

交互式列出正在运行的容器，可执行常见操作如进入、停止、查看详情等


- **使用**:

```sh
x docker fz ps
```