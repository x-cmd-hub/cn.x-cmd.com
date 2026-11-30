---
url: /mod/openai/image.md
---
# x openai image

图片生成

## 例子

生成一张狗的图片

```sh
x openai image create --prompt "a dog"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openai image create](#x-openai-image-create) | 根据一个提示创建一张图片 |
| [x openai image edit](#x-openai-image-edit) | 创建一张编辑或扩展过的图片 |
| [x openai image variation](#x-openai-image-variation) | 创建给定图片的变体 |


### x openai image create

根据一个提示创建一张图片


- **例子**:

创建一张关于 3 只可爱猫咪的图片

```sh
x openai image create --prompt "three lovely cats, yellow, gray, white"
```

- **使用**:

```sh
x openai image create
```

### x openai image edit

创建一张编辑或扩展过的图片


- **使用**:

```sh
x openai image edit
```

### x openai image variation

创建给定图片的变体


- **使用**:

```sh
x openai image variation
```