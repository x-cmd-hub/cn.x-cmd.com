---
url: /mod/plwr/cookbook-1.md
---

# 如何对网页截图

最近我需要在社交媒体分享一些有趣的网站, 但由于部分网站无法正确识别站外链接, 另外也可以让用户可以快速查看重点, 同时也方便作为笔记 ~ 就需要一种方便的方法将某网页导出为图片进行分享 ~

我们将为大家带来三种不同的场景下, 将 webpage 转换为图片的对应方法

## x-cmd 命令行方案: `x plwr shot`

这是基于 playwrigt 方案进行

## 最简单的办法 -- 浏览器插件

如果你不需要批量处理, 那么采用浏览器插件的方法将是最简单的方案.

我当前使用的是 GoFullPage

另外, 浏览器插件方案可以充分根据你的浏览器偏好( 例如代理 ), 相比之下 `x plwr shot` 的方案并没有采用你当前浏览器配置.

注意, 当你采用任何浏览器插件方案前, 请谨慎处理其权限要求 ~

## 其它线上的转换方案

注意, 下列工具网页都有广告, 并且注意隐私 ~

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): 有高级的参数配置
- [i2img](https://www.i2img.com/url-to-image): 支持 800px, 1280px, 1440px, 可以控制 jpeg, png, webp

或者, 你可以自行搜索:

- 用DuckduckGo [搜索 webpage to picture](https://duckduckgo.com/?q=webpage+to+picture)
- 用Bing [搜索 webpage to picture](https://www.bing.com/search?q=webpage+to+picture)


## 其它的未采纳解决方案

注意, 这些方案未采纳并非不行或者不好, 仅仅我还未做实验, 而且从项目质量上并没有进一步探讨.

我认为这个方案一定需要一个 html 沉浸, 因此需要一个主流的、大众的浏览器框架. 过旧的或者非大众的方案, 会在一些细节会有问题.

因此, 我并没有在基于 qt webkit 的 CutyCapt

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
