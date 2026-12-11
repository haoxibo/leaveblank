# 留白

**工作写满一屏，故事只占一行。**

留白是一款上班看 TXT 小说的摸鱼神器。它把书页缩成一扇透明小窗。你可以把它拖到屏幕上任意位置，给手头的工作留足地方，也给自己留一行故事。

**[下载留白](https://github.com/haoxibo/leaveblank/releases/latest)** · [使用说明](docs/guide.md) · [按设备选安装包](#选哪个版本) · [请作者喝杯咖啡](#联系-yellowmouse)

## 「随心输入」后面，怎么读到了萧炎？

[![Mac 上的真实使用截图。红箭头指向 Codex 输入框，留白的一行小说紧接在「随心输入」后面。](docs/images/codex-reading-detail.png)](docs/images/codex-reading.png)

这是我平时用 Codex 的桌面。「随心输入」是输入框的提示，从「望着挥手的萧炎」起，就是我正在读的小说。点图可以看完整截图。

## 透明小窗有什么特色？

- **想在哪儿读，就拖到哪儿。** 按住正文或小窗里的空白处就能移动，拖住边框就能调整大小。放在输入框旁、周报页边，或副屏的一角都可以。选「单行阅读」，点一下小窗，用方向键翻页，下一句仍在原处。
- **让这一行字融进眼前的窗口。** 右键小窗就能换字体、调字号、选文字颜色。Mac 上还能自选背景色，分别调节文字和背景的透明度，边调边看。图里用的是透明背景配灰字。换到白底文档，可以把字调深一点。
- **随时收起，原位接着读。** 按 **Esc** 隐藏小窗。Mac 上同时按住**左 Command 和右 Shift** 再松开，Windows 上按 **Ctrl + Alt + R**，就能回到刚才那一行。

## 先在 Mac 上读一页

1. 打开下载好的 DMG，把「留白」拖进「应用程序」并启动。点菜单栏的小叶子，选「打开主程序」。
2. 把 TXT 拖进书架，打开小说，点「迷你窗口」。右键小窗选「单行阅读」，再把它拖到想读的位置。
3. 点一下小窗，按 **↓ 或 →** 读下一页，按 **↑ 或 ←** 读上一页。按 **Esc** 收起。同时按住**左 Command 和右 Shift**，再松开两键，就能在原位接着读。经常切换桌面的话，右键开启「切屏后隐藏」即可。

想看这一行是怎么拖过去的？[看 19 秒小窗操作动图与快捷键](docs/guide.md#第一次用小窗读书)。

## 菜单栏那片叶子还能做什么？

读到「再看一章」的时候，可以给自己定个番茄钟。专注结束，留白会用一声提示音和一句台词提醒你起来活动。休息结束，点通知正文就能打开下面这个面板，准备好了再点「开始专注」。

<img src="docs/images/panel.png" width="380" alt="留白的 Mac 菜单栏控制面板，包含番茄钟、起身提醒、专注音乐和环境声">

- **给桌面配点声音。** 写东西时可以把林中小溪和晨鸟叠在一起，也可以放轻音乐。默认仅用耳机播放，耳机断开时会暂停。
- **把自己的歌带进来。** 在「专注音乐」里粘贴哔哩哔哩视频、合集或音频直链，添加的曲目就会加入随机轮播。听到喜欢的可以收藏，不合口味的点「不喜欢」，以后会跳过。

## 下班路上，从刚才那段接着读

在同一 Wi-Fi 下打开 Mac 和手机上的留白，开启「局域网同步」，扫码或粘贴配对码绑定设备。书架和每本书读得最远的位置会自动同步。电脑上一行只能放十几个字，手机上一屏能放好几段，换过去依然能接上那句话。

上车后，已经传到手机的小说可以离线读。晚上换柔和的夜间配色，想歇歇眼睛也可以打开朗读。下次回到同一 Wi-Fi、两端打开留白时，手机读过的进度会传回去。

## 选哪个版本？

| 设备 | 下载与安装 | 适合怎么用 |
| --- | --- | --- |
| Mac | [下载 DMG](https://github.com/haoxibo/leaveblank/releases/download/v1.23.2/LeaveBlank-1.23.2-macOS-arm64.dmg)，适用于 Apple 芯片、macOS 13 或更高版本 | 透明单行阅读、菜单栏番茄钟、音乐和多设备续读 |
| Windows | [下载 Setup.exe](https://github.com/haoxibo/leaveblank/releases/download/v1.23.1/LeaveBlank-1.0.0-Windows-Setup.exe)，适用于 Windows 10 / 11，需 .NET Framework 4.8 | 透明单行阅读、番茄钟，以及与 Mac、手机的局域网续读 |
| 安卓手机 | [下载 APK](https://github.com/haoxibo/leaveblank/releases/download/v1.23.1/LeaveBlank-1.6.1-Android.apk)，适用于 Android 8.0 或更高版本 | 局域网续读、夜间阅读、自动翻页和朗读 |
| iPhone | [下载待签名 IPA](https://github.com/haoxibo/leaveblank/releases/download/v1.23.1/LeaveBlank-1.1.1-iPhone-unsigned.ipa)，适用于 iOS 16 或更高版本，需自行签名 | 局域网续读、柔夜配色、书签、搜索和系统朗读 |

在 Windows 上，打开书架，导入 TXT 后点「透明小窗」。按 Esc 隐藏，按 Ctrl + Alt + R 恢复。需要续读时，在「设备同步」粘贴 Mac 或手机的配对码。如果对方换了 IP，重新粘贴它的新配对码即可。

## 联系 YellowMouse

有问题或建议？在 Mac 主窗口左侧点「关于留白」，就能直接看到微信好友码、反馈邮箱和支付宝支持码。也可以写信给我。[2603707074@qq.com](mailto:2603707074@qq.com)

| 联系与建议 | 支持持续开发 |
| :---: | :---: |
| <a href="docs/images/wechat.jpg"><img src="docs/images/wechat.jpg" width="210" alt="YellowMouse 的微信好友二维码"></a> | <a href="docs/images/alipay.jpg"><img src="docs/images/alipay.jpg" width="210" alt="YellowMouse 的支付宝收款码，金额 9.90 元"></a> |
| 微信 · YellowMouse | **请开发者喝杯咖啡**<br>如果留白陪你读过几页喜欢的书，欢迎请我喝杯咖啡。<br>支付宝 ¥9.90，自愿支持。 |
