---
url: /mod/hotkey/cookbook-1.md
---

# 不会写命令？按 Ctrl+X 让 AI 帮你

每次在终端敲命令，是不是经常遇到这些情况：

- 命令参数太复杂，记不住怎么写？
- 输错命令满屏 error，不知道哪里有问题？
- 百度搜索半天，还是不确定正确写法？

**按 Ctrl+X，AI 帮你搞定！** 这是 x-cmd 提供的终端 AI 助手功能，只需按一下快捷键，描述你的需求，AI 就能给你正确的命令。

## 快速上手

```bash
# 配置 AI 助手
x hotkey co init

# 将 AI 助手与 Ctrl+X 快捷键绑定
x hotkey use co
```

启用后，**在任何命令执行出错或不会写时，按 Ctrl+X 即可唤醒 AI 助手**。

## 应用场景

### 场景 1：命令不会写

你想删除三天前修改的文件，但不记得 `find` 命令的参数。按 **Ctrl+X** 呼出 AI 助手，然后输入你的需求：

```
🤖: 我想删除三天前修改的文件
```

AI 马上给你正确的命令：

```bash
find . -mtime +3 -type f -exec rm {} \;
```

### 场景 2：错误信息看不懂

你运行 `docker` 命令，结果满屏英文错误，看得头皮发麻：

```
$ docker run nginx
docker: Error response from daemon: driver failed programming external connectivity on endpoint web:
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use.
```

按 **Ctrl+X** 呼出 AI，把错误信息贴给它：

```
🤖: 这个错误是什么意思？怎么解决？
```

AI 立刻分析错误原因并给出解决方案：

```
端口 80 被占用，需要先停止占用端口的进程，或者使用其他端口：
docker run -p 8080:80 nginx
```

**再也不用复制错误信息去百度搜了！**

### 场景 3：跨平台命令

你在公司用 macOS，回家用 Linux 服务器，某些命令参数不一样：

```
$ tar -I pigz -cf archive.tar.gz folder/
tar: unrecognized option '-I'
```

按 **Ctrl+X** 呼出 AI，描述你的问题：

```
🤖: 这个命令在 macOS 上为什么不能用？
```

AI 知道当前是 macOS，给出兼容写法：

```
macOS 上没有 pigz，使用系统自带的 gzip 即可：
tar -czvf archive.tar.gz folder/
```

## 对比浏览器搜索

| 场景 | 浏览器搜索 | 按 Ctrl+X |
|------|----------|-----------|
| 查命令写法 | 搜"linux 删除三天前文件命令"，翻n条结果，对比哪个靠谱 | 描述需求，AI 直接给答案 |
| 解决报错 | 复制错误信息 → 粘贴搜索 → 找博客 → 对比解决方案 | 把错误贴给 AI → 秒得解决方案 |
| 查参数用法 | 搜"tar 命令参数" → 看长篇 man 手册 | 问 AI → 简单易懂的中文解释 |

**效率提升**：

- 不用切换窗口（浏览器 ↔ 终端）
- 不用翻广告和垃圾内容
- AI 认识你的系统，给出的答案更精准

## 常见问题

### Q: 按 Ctrl+X 没反应？

- 首先运行 `x hotkey use co` 启用功能
- Bash 3.x 需要按两次 Ctrl+X，Bash 4.x/Zsh 按一次即可
- 确保当前终端是 Bash 或 Zsh

### Q: 需要配置 API 密钥吗？

需要的。首次使用会引导你配置 AI 提供商（OpenAI、Claude 等）的 API 密钥。

### Q: 支持哪些 AI 提供商？

支持主流 AI 服务：OpenAI、Claude、DeepSeek、Gemini、通义千问等。

