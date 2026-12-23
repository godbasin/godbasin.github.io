---
title: 给自己的猫做了两款 iOS 游戏，才发现「什么都不按」也算操作
date: 2026-12-23 20:00:00
---

我家的猫叫牧羊猪，平时叫它阿猪。给它做了两款游戏，一款叫《下班了喵》，另一款叫《有猫了喵》。把两段实机录屏放在一起看，有个挺有意思的问题：如果玩家把手从屏幕上拿开，接下来应该发生什么？

<!-- more -->

## 六点了，先别急着跑

《下班了喵》里，电梯就在前面，老板来回走，门禁卡偏偏在文件柜顶上。只看距离，当然是一路往右跑最快。可要是刚跳上柜子，老板也正好转过身呢？

![猫咪在文件柜顶拿到门禁卡](https://raw.githubusercontent.com/godbasin/kitty-games/main/run/key.png)

这时候，停在工位上装忙也是一种操作。到了第九关「谁在打印」，从地面经过打印机会喷纸。可以先观察巡逻路线，再决定要不要走这条路。

[看一小段打印机实机录屏](https://github.com/godbasin/kitty-games/blob/main/run/printer.mp4)

做前端时，如果一个按钮按下去毫无反应，我会先检查点击事件有没有触发。换成这个场景，排查起来得多问一句：是松开方向键以后猫还在走，还是猫已经停了，老板却刚好看见了它？

我会把这两个问题拆开测。先找一段没有巡逻干扰的路，按住方向键跳起来，在空中松手，落地后观察猫还会不会继续跑。然后回到工位，等老板走过来，分别试一次提前停下和临近时才停。前一次看输入，后两次看玩家能不能读懂巡逻节奏。

## 到家了，慢慢挑

《有猫了喵》里，手停下来的原因可能只是想多看两眼尾巴。

![选择猫咪的花色和尾巴](https://raw.githubusercontent.com/godbasin/kitty-games/main/home/coat.jpg)

捏猫的时候，猫占了画面很大一块。到了书房，周围多了书桌、窗户和家具，猫就小多了。选花色时很显眼的一块斑纹，缩小以后还认得出来吗？

一个简单的检查办法是把捏猫、房间和出门后的画面放在同一台手机上，按实际游玩大小看。先不看名字，只凭耳朵、尾巴和身上的色块找自己的猫。如果必须把截图放大才能认出来，下一步就值得检查轮廓和配色。

[看看书房](https://raw.githubusercontent.com/godbasin/kitty-games/main/home/room.jpg) · [看看海边](https://raw.githubusercontent.com/godbasin/kitty-games/main/home/tram.jpg)

回到后院，撒一勺玉米，等小鸡小鸭围过来。这段时间手上也没什么操作，可我很喜欢看它们到底挤不挤得下。

[看后院喂食的实机录屏](https://github.com/godbasin/kitty-games/blob/main/home/17-feeding.mp4)

## 如果你也想试试

两款游戏都可以在上架地区的 App Store 免费下载，含可选内购。

- [下班了喵 · Kitty Run](https://apps.apple.com/app/apple-store/id6849708743?pt=129989785&ct=kr_gh_blog&mt=8)，横屏游玩，首次进入需要使用 Apple 登录。也可以在微信搜索「下班了喵」体验小游戏。
- [有猫了喵 · Kitty Home](https://apps.apple.com/app/apple-store/id6847158600?pt=129989785&ct=kh_gh_blog&mt=8)，竖屏游玩，适合慢慢捏一只自己的猫。

如果你愿意[给我留个反馈](https://github.com/godbasin/kitty-games/issues/new)，我特别想知道两件事。玩《下班了喵》时，你第一次决定停下来躲一躲，是看到了什么？玩《有猫了喵》时，你最想给自家猫补上哪块花纹？
