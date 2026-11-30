---
url: /mod/mac/wallpaper.md
---
# x mac wallpaper

桌面壁纸管理

## 例子

查看桌面 1 使用的壁纸

```sh
x mac wallpaper info 1
```

更换当前桌面的壁纸为 "$HOME/xcmd.png" 图片

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | 获取指定桌面壁纸路径。(默认为1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | 设置桌面壁纸为指定文件路径的图片。(需要在非全屏状态下设置) |


### x mac wallpaper info

获取指定桌面壁纸路径。(默认为1)


- **使用**:

```sh
x mac wallpaper info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 桌面编号 |


### x mac wallpaper set

设置桌面壁纸为指定文件路径的图片。(需要在非全屏状态下设置)


- **使用**:

```sh
x mac wallpaper set <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 图片路径 |
| `#2` | 桌面编号（默认为当前桌面） |
