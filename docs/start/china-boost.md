---
url: /start/china-boost.md
---

# 国内用户体验优化

<a href="https://gitee.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/Gitee-x--cmd%2Fx--cmd-blue?logoColor=C71D23&style=flat&colorA=18181B&colorB=107fbc&logo=gitee"
    alt="Gitee:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>
<a href="https://gitcode.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/GitCode-x--cmd%2Fx--cmd-blue?logoColor=DA203E&style=flat&colorA=18181B&colorB=107fbc&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAMAAADVRocKAAAAPFBMVEUAAADbIEDaID7aID/bID7fIEDaID7bIEDaID7aID7bID7cIEDbID3aID/aID/aID/YID3aID7dID7aID5zWHPKAAAAE3RSTlMAIN+/7xCfQGCAkDBwz69QcM9vGOdDSAAAArBJREFUaN7tmdtS7SAMhoEknArtUt7/XbfjdmbrsiQE2gtn+905o3+aIwHN/4d9w9yBPYqvrn3gYE+BrhMv3rUTqj+uUE/Q+qAPS+oUoUm4aKflE7YR0Ns1eRlM+owfrmlwUZlaaFp2TZxesenBx3D0c5vD01h4apul0oi+a/Pssv6GbYV4s36rUnywLRKk+K/C1ipp9fP2vVQ5A14nD9YY1Bh41U2f92i/fHOKScBzTXMBg9hxmjnknvXIhK9HJTr3/rPby2Y+KM8G+iMvnv5qSFBbwzfN80M+DKfAujMDMvA1MVZRQduQgTCYAdvpSZn0KUlR1QLRKC2A5Up03oCx0QP4wuYs8mNrnbOeshfqh7NRoBXRTjn/0yN0qQPpZgcM3OyAuduB7W4HDnUXU0zewwc+pxI2UuXYserntzaEXMJom/nZiw/ukS8iOUJ14q7z0p4hNpyyCWlQAD9UZJLwR1moaJmd2D57SFNLBlgPwoQHXBTc+MJCOGzhYAxYuSllHPX7wDDkYQup38nC+85ehwKF/Y8iI0HhKMkDsG0R+nu1+hlvC2XvF9LWrSKdId+byaRZGjUF0J12WSHKdYntWa4XLXC2O2Homv3HdgdAuiYJ/V7GSQMvPZWwVkedegdmSCJdsCE+OtmZrtRXZiCQ+oYm3/OA341w0+o79hNt4y3o9Z18kDwU+gE7w5o9bTMp8itun4XZ0fQv3WjZKv4HBMVLtBBeizP/4Qj7+PNpaR2ghN4jxflHodWvJJA/XWPIHiUD6h+Ya5NA5xw2gSx2y/L79a0WnJU6fl2ft7Cuf6cFZ9WNr9eXSbP6MDod41yYknqR1b73M6w7kUm9B2pMQJj6Z7hTyuuJIKvjHswCNlf+4wuZVWz050ZcjmQugkJJO1SHf88E8DluZH75CfwBt54WqcTQWY8AAAAASUVORK5CYII="
    alt="GitCode:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>

为保证国内用户的体验，做了大量工作：

::::ul
:::li 中英双语支持
除了日志，所有帮助文档和演示都提供中英双语版本，方便理解和使用。默认语言将根据环境语言自动切换。

为了方便故障排除，日志统一采用英文记录。由于解决方案可能涉及多种语言，使用英文日志能确保用户在搜索问题解决方案时，无论使用何种语言，都能通过粘贴英文日志获得更全面的搜索结果，避免遗漏潜在的解决方案。
:::

:::li 国内镜像加速
所有发布的索引元文件都会在中国地区同步发布，确保能以更快的速度下载所需资源。
:::

:::li 双平台二进制包发布
二进制包在国外发布到 GitHub 的同时，也会在国内发布到 codeberg.org 或者 NPM 上，保证中国用户也能享受到高速下载体验。
:::

:::li 资源打包托管
对于重新打包的外部资源，例如 [tldr](/mod/tldr.md)，都会提供中国区的镜像，进一步提升下载速度。
:::

:::li 便捷的镜像源和代理配置工具
在 [apt](/mod/apt.md)、[apk](/mod/apk.md)、[brew](/mod/brew.md) 等模块提供 mirror 子命令用于配置国内镜像源（如清华源），无需手动修改配置文件，简化操作流程。除此之外，还可以借助模块内的 proxy 子命令轻松设定应用专属代理。
:::
::::

## 如何排查是否启用体验优化？

一般情况下，<u>安装 X-CMD 时自动感知网络与当前环境的相关配置，启用体验优化</u>。若未启用可以通过下面的方式进行排查。

::::ul
:::li 语言设置
**帮助文档、数据信息与补全项启用中文优先**：由 `lang` 模块管理驱动

```sh
# 查看当前首选项语言
x lang get
# 设置首选使用的语言为中文
x lang use zh
```
:::

:::li 下载源设置
**X-CMD 二进制包、外部信息与索引源文件启用国内下载镜像源**：由 `websrc` 模块管理驱动

```sh
# 查看当前设置的下载源
x websrc
# 设置下载源为国内镜像
x websrc use cn
```
:::
::::

## 我们仍在努力

部分软件内部代码所指向的下载源（如 Terraform 插件下载）可能存在访问问题。虽然可以通过修改源码重新编译或进行系统级的证书修改和重定向来解决，但这些方法的侵入性较强，因此暂时没有采用。

例如，[asdf](/mod/asdf.md) 依赖 github，用户除了可以通过 `http_proxy` 来设定当前 shell 环境代理，也可以使用 `x asdf proxy set` 命令来设定 asdf 的代理。日后用户使用 `x asdf` 时，x-cmd 会自动读取代理配置文件，并通过代理方式使用 asdf。

## 欢迎交流

中国区的软件供应链还有诸多可改善的地方，欢迎大家加入微信群参与讨论。

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">x-cmd 用户交流</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">扫描添加小助手，完成验证即可加入 x-cmd 用户交流群，用于交流使用心得和分享最佳实践</td>
            <td class="table-border-right">x-cmd 订阅号，会定期发布 x-cmd 官网上的新文章</td>
        </tr>
    </tbody>
</table>

