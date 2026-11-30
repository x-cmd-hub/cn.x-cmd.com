---
url: /start/wen.md
---

# 漫谈 X-CMD 之 `文` 义

**从效用上，X 取材于下面五个含义：**

::::ul
:::li Expression
思维的载体，意志的表达
:::
:::li Execution
执行
:::
:::li Extension
人类意志的延伸
:::
:::li Exploration
好奇和探索，是文明发展的核心动力
:::
:::li Cross
各种强大工具所形成的乘法效应
:::
::::

**从含义上 - 人与 X：**

人与 X 构成了 `文` 这个字，也是 x-cmd 团队的图腾。X 是工具，人是主体。

<div class="grid grid-cols-4 gap-x-4">
    <div class="flex items-end justify-center"><img src="/image/start/taowen.webp" alt="朱书陶文" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/dazhuan.webp" alt="大篆" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/xiaozhuan.webp" alt="小篆" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/kaishu.webp" alt="楷书" /></div>
    <div class="text-center border rd mt-4 py-2 text-sm">朱书陶文</div>
    <div class="text-center border rd mt-4 py-2 text-sm">大篆</div>
    <div class="text-center border rd mt-4 py-2 text-sm">小篆</div>
    <div class="text-center border rd mt-4 py-2 text-sm">楷书</div>
</div>

## X 与 `文` 图腾

2019 年，我实现了可以到处运行 TypeScript 和 JavaScript 的 TypeShell（用 [upx](/pkg/upx.md) 压缩后的 15 兆的单可执行文件），但不久，就发现 [npx](/mod/npx.md) 和 [deno](/pkg/deno.md)，这两个工具让我意识到必须要将目标升化为任何的代码 -- Execute Any script ... 很自然，就以 `x` 为命令。

在这个过程中，我用 TypeScript、Golang、C、Bash 分别尝试进行实现，最终采用了甚不熟悉的 Shell+ AWK 作为实现的最终方案。经过三年努力，x-cmd 最终成形，已可实用。在这个过程中，`x` 和 `文` 逐渐变成了我们的 `"部落图腾"`。

结合对 x-cmd 的能力，关于 `x` 这个图腾，作为 `部落祭师` 的我也有了一些奇奇怪怪的解析。

### 雷神之锤、云、闪电

::::ol
:::li 强大的执行命令工具 Execution
可以基于 x-cmd ，下载二进制或者脚本，实现任何功能 -- 就好比雷神的锤子。
:::

:::li 由云计算所带来本地能力的扩展 Extension
x-cmd 的目标是利用网络，将云的能力引进到 terminal。
:::

:::li CROSS 与乘法效应
在开发的过程中，我意识到，各种云的 CLI 和本地命令工具的组合使用，能够产生巨大的乘法效应，也符合 Unix 的设计哲学 -- 以文本为联结载体，小而美的工具组合解决问题。
:::

:::li 云而生的闪电
雷神之锤最强的能力来自 `云` 而生的闪电。这个意象，暗合了人在使用 x-cmd 作为粘结所整合本地和云上的能力，所带来超强组合能力。
:::
::::

### 朱书文字 与 '文' 字图腾

::::ol
:::li 考古发现
在不断思考编程语言、人类语言、文字的过程中，我看到一个有意思的考古发现，[朱书文字](https://zh.wikipedia.org/wiki/%E6%9C%B1%E4%B9%A6%E6%96%87%E5%AD%97)。
:::

:::li 四千年的传承
虽然朱书文字不是一个成熟的书写系统，但四千年过去了，陶文中的那个符号（`文`）在后人看来是如此熟悉。
:::

:::li 文明的起点
有趣的是，这个 `文` 字符号，是当今中文考古能认的最早的文字。而文字的出现是人类抽象能力和文明里程碑事件，标志着文明的开始。当我们看到 `文字` 这些词汇，里面的 `文` 字更让我们无比感慨。
:::

:::li 人在上，乂在下
细看朱书 `文` 字，可以看到 `人` 在上 `乂` 在下：

- **人在上，不再是天象在上**：人试图发现并掌握规律
- **关于 '乂'**：单字可以理解为除草（农耕文明），引申为治理之义。但是单以文的字型，根据《说文解字》，则是象。这个其实很形象。因为 `乂` 很像是龟壳的裂纹，例如八卦中的六爻中的 `爻`，也是因此而生
- **象之，纹之，名之，律之**：迷信终究结束，规律不断迭代。理性之光初现，人类文明开始
:::

:::li 图腾之两维
这就是我所取的意象，人与 X，构成了这个图腾之两维。
:::

:::li 思维的载体
`文` 不仅是交流，更是思维的载体；文字所序列化的，是文明，是后世人类在大脑中所装的操作系统。
:::

:::li 陶文中的另外一个字
有意思的是，陶文中的两个字，既有被解读为文尧，也有被解读为文命、文令。

- 尧以文德号令天下是汉儒的美丽传说，[竹书纪年](https://zh.wikipedia.org/wiki/%E7%AB%B9%E6%9B%B8%E7%B4%80%E5%B9%B4) 虽然不见得完全真实，但所描述的更贴合人性，[陶寺扁壶何以朱书"文令"](https://www.cssn.cn/kgxc/kgxc_kgsb/202308/t20230803_5676783.shtml)
- 另外一个解读为文易，易这个字，很有趣，有很多想象空间。这也算是先人留给我们的浪漫吧
:::
::::

### 人 x AI

::::ul
:::li 思维的风云际会
人类思维的风云际会，总让人激动不已，只是我们日后不断见证的是，交流思维的一方，更多的是 LLM/AI。
:::
:::li 人类文明的下一个阶段
这是人类文明的下一个阶段：人 x AI。
:::
::::

## 最后

风云变幻之世，人类对未知的乘风破浪，是文明源源不断的前进动力。这就是 `人` 与 `x` 的故事。这个 x 可以是平白无奇，也可以是精彩纷呈。你来决定。

## 参考

- [文部](https://zh.wikipedia.org/wiki/%E6%96%87%E9%83%A8)
- [朱书文字](https://zh.wikipedia.org/wiki/%E6%9C%B1%E4%B9%A6%E6%96%87%E5%AD%97)
- [陶寺扁壶何以朱书"文令"](https://www.cssn.cn/kgxc/kgxc_kgsb/202308/t20230803_5676783.shtml)
