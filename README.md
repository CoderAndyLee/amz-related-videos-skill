# 亚马逊类目红人视频分析 Skill · 案例资料包

> 用 Agent Skill 把「类目红人视频库」的数据获取与整理，从 20 多个小时压到 30 分钟以内。

> 作者：[Andy聊跨境](https://www.amzandy.cn) · 企业微信 `andylee610`（备注 红人视频 Skill）
>
> GitHub 下载慢？Skill 源码和案例库也可以走 [备用下载地址](https://www.amzandy.cn/resources?resource=9f852279-26f4-47da-bbd7-ce1506ba33c5)。

[交流与社群](#交流与社群) · [仓库内容](#仓库内容) · [怎么用](#怎么用) · [数据口径](#案例数据口径) · [获取 Skill](#获取-skill) · [版权](#版权声明)

## 交流与社群

使用或制作这个 Skill，以及和 AI 交互的过程中遇到任何问题，都欢迎来交流。我们建了一个**跨境 AI 交流社群**：如果你也想做或尝试这类 Skill，想找到组织和群主一起讨论，欢迎加入。

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/qr-ai-group.png" alt="跨境 AI 交流群二维码" width="160" /></td>
    <td align="center" width="33%"><img src="assets/qr-wecom.png" alt="企业微信二维码 andylee610" width="160" /></td>
    <td align="center" width="33%"><img src="assets/qr-gzh.png" alt="公众号 Andy聊跨境 二维码" width="160" /></td>
  </tr>
  <tr>
    <td align="center"><strong>跨境 AI 交流群</strong><br />扫码加入交流群</td>
    <td align="center"><strong>企业微信</strong><br /><code>andylee610</code></td>
    <td align="center"><strong>公众号</strong><br />Andy聊跨境</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/qr-blog.png" alt="Andy聊跨境个人博客二维码" width="160" /></td>
    <td align="center"><img src="assets/qr-github.png" alt="GitHub 主页二维码 CoderAndyLee" width="160" /></td>
    <td></td>
  </tr>
  <tr>
    <td align="center"><strong>个人博客</strong><br /><a href="https://www.amzandy.cn">amzandy.cn</a></td>
    <td align="center"><strong>GitHub 主页</strong><br /><a href="https://github.com/CoderAndyLee">CoderAndyLee</a></td>
    <td></td>
  </tr>
</table>

> 群二维码有效期较短。如已过期，请添加企业微信并备注「进群」。

其他入口：[博客 www.amzandy.cn](https://www.amzandy.cn) · [关于 Andy](https://www.amzandy.cn/about) · [知无不言 @Andy聊跨境](https://www.wearesellers.com/people/Andy%E8%81%8A%E8%B7%A8%E5%A2%83) · [GitHub @CoderAndyLee](https://github.com/CoderAndyLee) · [B站](https://space.bilibili.com/123825708) · [小红书](https://www.xiaohongshu.com/user/profile/5bf3f472072c310001566289) · [抖音](https://www.douyin.com/user/MS4wLjABAAAAh5LCdk8fqTBmwlSVjhkhdz4LG4qweglXbn2-e_RhVGh5Id3ZEEQDDDycCDGKwmRr) · 邮箱 `andyylee1997@163.com`

---

## 仓库内容

文章《Agent Skill x 亚马逊红人开发 - 我把类目红人视频库从 20 多个小时压到 30 分钟》的配套案例成品。样本取自亚马逊 Outdoor Generators（Portable Power Station）类目 Best Sellers Top 100，所有文件都是 Skill 一次完整实跑的输出，不含原始抓取数据和中间文件。

| 文件 | 内容 |
| --- | --- |
| `红人视频数据库_Outdoor Generators Top100_20261201.xlsx` | 类目红人视频数据库，10 个工作表：说明、总表、ASIN 透视、品牌透视、时长分布、创建者类型、上传趋势、红人评分表、触达顺序、六阶段跟进表 |
| `红人视频数据看板_Outdoor Generators Top100_20261201.html` | 单文件交互看板，三个 Tab：类目视频分析、类目红人墙、ANDY聊跨境 |
| `Agent Skill x 亚马逊红人开发 - 我把类目红人视频库从 20 多个小时压到 30 分钟.md` | 文章全文（博客 / 知无不言发布版） |
| `imgs/` · `assets/` | 文章封面图、上方联系二维码 |

## 怎么用

- **下载**：在 GitHub 上点开 HTML 看到的是源代码，要下载到本地才能看。单个文件：进入文件页，点右上角「Download raw file」；整个仓库：首页绿色「Code」按钮 → 「Download ZIP」。
- **Excel**：用 Excel 或 WPS 直接打开。先看「说明」和「红人评分表」，再按「触达顺序」排建联。
- **看板**：双击 HTML 用浏览器打开即可，单文件、离线可用，不需要安装任何东西。支持筛选、排序、展开红人详情和创作历史趋势图。红人头像来自亚马逊图片地址，需要联网才会显示。
- **文章**：在 GitHub 上直接阅读；图片存在图床，需要联网。

## 案例数据口径

- 类目：Outdoor Generators（Portable Power Station），Best Sellers Top 100
- 采集日期：2026-12-01
- 产品 100 个，其中 91 个有相关视频，覆盖 39 个品牌
- 视频 2,295 条，其中红人视频 1,968 条，其余为评价视频、买家视频、卖家视频和品牌视频
- 创作者 993 位，其中红人（Influencer）787 位
- 431 位创作者的亚马逊主页挂了站外社媒链接，共 848 条（Facebook、Instagram、TikTok、Pinterest、LinkedIn 等）

> 数据说明：亚马逊商品页每次只随机嵌入 10 条视频，本案例通过多轮刷新取样去重，视频多的商品页仍可能有少量遗漏；页面标注的视频总数比实际少。页面数据里没有播放量、曝光和报价，红人评分是初筛结果，不能等同于实际效果。

## 获取 Skill

文章里用到的完整 Skill 源码和案例库已打包整理，获取方式见文章开头的「Skill 资料下载链接」，或直接访问：[amzandy.cn/resources](https://www.amzandy.cn/resources?resource=9f852279-26f4-47da-bbd7-ce1506ba33c5)。

## 关于 Andy

**Andy Lee ｜ 跨境电商操盘 · AI 跨境应用探索**

工科思维烙印的一线跨境电商操盘手，也是一名把数据、编程和 AI 带进真实跨境业务现场的“跨界玩家”。长期关注精细化运营、团队与 SOP、数据分析，以及人工智能深度赋能跨境电商业务场景。完整介绍见 [amzandy.cn/about](https://www.amzandy.cn/about)。

## 版权声明

本报告与配套数据看板由 Andy 原创出品。数据采集自 Amazon 商品页的公开可见信息（Related Video 模块），分析结论与评分方法为原创整理。

允许个人学习、引用与转发，请注明出处「Andy · https://www.amzandy.cn」；商业使用、转载洗稿或未标注出处的二次分发，需事先取得授权。

页面内的红人名称、头像与站外社媒链接均来自各自作者在亚马逊平台的公开主页信息，相关权利归原作者所有，本报告仅作分析交流用途。
