---
url: /mod/deepseek/cookbook-1.md
---

# x deepseek - 命令行集成 DeepSeek AI 服务

## 获取 DeepSeek 的 API KEY

对于新用户，`DeepSeek` 免费提供了价值 `10` 元人民币的 `API` 额度，供您体验其 AI 服务。

::: tip
注册并登录 DeepSeek 账号后，你可以在 https://platform.deepseek.com/api_keys 获取 API Key
:::

注册并登录 `DeepSeek` 账号后，你可以在 [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) 获取 `DeepSeek API Key`。

获取方法如下：

::::ol
:::li 访问 API Keys 页面
访问 [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) 网页
:::

:::li 创建新的 API Key
点击网页左侧菜单的 `API keys` 选项 -> 点击 `Create new API key` 按钮
![deepseek.api_key_1.webp](/image/mod/deepseek.api_key_1.webp)
:::

:::li 填写名称并创建
在弹出的表单中填写 `Name` -> 点击 `Create API key` 按钮
![deepseek.api_key_2.webp](/image/mod/deepseek.api_key_2.webp)
:::

:::li 复制 API Key
创建成功后，点击 `Copy` 按钮将 `API keys` 复制到剪贴板
![deepseek.api_key_3.webp](/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
请妥善保管您的 API Key，避免泄露
:::

## 初始化 x-cmd 的 deepseek 配置

`x-cmd` 提供了便捷的命令来配置 `DeepSeek` 服务，并在命令行中直接访问 `DeepSeek` 的 `AI` 功能。

运行以下命令，即可快速为您完成配置：

```sh
x deepseek init
```

![init.webp](/image/mod/deepseek.init.webp)

运行该命令后，您将看到一个 TUI 配置界面。在此界面中，您只需将获取的 `DeepSeek API Key` 粘贴到指定位置，然后移动到 `execute` 处按下回车键即可完成初始化配置。

## 使用 DeepSeek AI 服务

`x-cmd` 提供 `@ds` 命令在命令行中使用 `DeepSeek` 的 `AI` 服务。

::::ul
:::li 获取即时帮助和答案
```sh
@ds "一条命令：更改文件的所有者"
```
![deepseek.chat_1](/image/mod/deepseek.chat_1.cn.webp)
:::

:::li 解读代码文件
```sh
@ds -f ./code.py "检查代码是否存在潜在问题"
```
![deepseek.chat_2](/image/mod/deepseek.chat_2.cn.webp)
:::

:::li 分析命令运行结果
```sh
jq --help | @ds
jq --help | @ds "如何提取JSON文件中指定字段的值"
```
![deepseek.chat_3](/image/mod/deepseek.chat_3.cn.webp)
:::
::::

您可以通过上述方式将 `DeepSeek AI` 集成到工作流中，以便在开发工作中随时随地使用 `DeepSeek AI`。

---

[更多] 如果想进一步了解 deepseek 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/deepseek
