---
url: /mod/weixin/listen.md
---
# x weixin listen

长轮询监听微信消息

## 例子

启动消息监听

```sh
x weixin listen poll
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | 长轮询获取新消息 |


### x weixin listen poll

长轮询获取新消息


- **使用**:

```sh
x weixin listen poll [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 轮询超时时间（毫秒） |
