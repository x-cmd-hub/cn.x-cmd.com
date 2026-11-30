---
url: /mod/writer.md
---
# x writer

使用 AI 模型来处理文本

## 例子

使用 AI 翻译成中文

```sh
echo hello world | @zh
```

使用 AI 翻译成中文

```sh
@zh hello world
```

使用 AI 翻译成西语

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

生成中文文本摘要

```sh
cat ./txt | @zh abs
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x writer init](/mod/writer/init.md) | 使用交互模式初始化代理配置 |
| [x writer --cfg](/mod/writer/--cfg.md) | 配置管理，可管理 AI 模型、默认风格 |
| [x writer abs](/mod/writer/abs.md) | 编写文本摘要 |
| [x writer refine](/mod/writer/refine.md) | 精炼文本 |
| [x writer expand](/mod/writer/expand.md) | 扩展文本 |
| [x writer tran](/mod/writer/tran.md) | 翻译文本 |
| [x writer explain](/mod/writer/explain.md) | 解释文本 |
| [x writer polish](/mod/writer/polish.md) | 优化改写文本，使句式更工整友好 |
