# WIPI-X

[한국어](../../README.md) · [English](en.md) · [日本語](ja.md) · **简体** · [繁體](zh-TW.md)

WIPI-X 是一款安卓模拟器，可以运行韩国 KTF、LGT、SKT 的功能手机游戏和 Java 游戏（J2ME MIDP）。游戏文件和存档都保存在本机。

[**从 Google Play 安装**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [0.1.123 版本说明](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123)

<p align="center">
  <a href="../../assets/screenshots/v123-forest.png"><img src="../../assets/screenshots/v123-forest.png" width="32%" alt="使用竖屏标准键盘在森林里收集信件"></a>
  <a href="../../assets/screenshots/v123-stars.png"><img src="../../assets/screenshots/v123-stars.png" width="32%" alt="使用左右分开的键盘收集夜空中的星星"></a>
  <a href="../../assets/screenshots/v123-reef-phone.png"><img src="../../assets/screenshots/v123-reef-phone.png" width="32%" alt="竖屏操作潜水艇收集两枚宝石"></a>
</p>

画面中的三款示例游戏专为截图制作。应用不附带游戏。

## 添加游戏

应用不附带游戏。在空白游戏库中点 **Add a file**，选择自己的 `.zip`、`.jar` 或 `.wipix` 文件。只含一款游戏的 ZIP 可以直接打开，无需解压。

添加第一款游戏后，还可以通过 **Add** 选择文件夹。轻点游戏即可开始，长按后选择 **Game details** 可以查看详情。

[入门指南](../../docs/GETTING_STARTED.md#quick-start-in-english) · [兼容性说明](../../docs/COMPATIBILITY.md#english) · [游戏目录](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略](https://retrobook.valiostudio.com/)

<p align="center">
  <a href="../../assets/screenshots/v123-library-titles.png"><img src="../../assets/screenshots/v123-library-titles.png" width="49%" alt="列出三款游戏和两项收藏的游戏库"></a>
  <a href="../../assets/screenshots/v123-reef.png"><img src="../../assets/screenshots/v123-reef.png" width="49%" alt="在方形掌机上操纵潜水艇收集宝石"></a>
</p>

## 调整屏幕按键和手柄映射

在 **Settings → Screen & keypad → Move & resize** 中移动按键或调整大小。横屏和竖屏的布局分别保存。 选择 **Overlay** 后可调整按键不透明度。即使设为 0%，触摸原来的位置仍可操作。

要横屏运行游戏，请在 **Keypad settings** 的高级显示设置中把游戏方向设为 **Landscape**。

<p align="center">
  <a href="../../assets/screenshots/v123-reef-wide.png"><img src="../../assets/screenshots/v123-reef-wide.png" width="100%" alt="横屏时分列游戏两侧的方向键和数字键"></a>
</p>

在 **Settings → Key mapping** 中设置手柄或键盘。点 **Test keys**，按下十字键右键，就能看到游戏收到的是哪个手机按键。

<details>
<summary>查看手柄按键测试</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-keymap.png"><img src="../../assets/screenshots/v123-keymap.png" width="49%" alt="手柄通用按键映射"></a>
  <a href="../../assets/screenshots/v123-test.png"><img src="../../assets/screenshots/v123-test.png" width="49%" alt="测试向右键的输入"></a>
</p>

</details>

[掌机和手柄设置](../../docs/HANDHELDS.md#english)

## 切换到功能手机菜单

打开 **Settings → App appearance → Turn on the 2G feature phone shell**，分别选择手机主题和运营商游戏库。喜欢的手机菜单可以搭配另一家运营商的游戏库。

<p align="center">
  <a href="../../assets/screenshots/v123-hill.png"><img src="../../assets/screenshots/v123-hill.png" width="32%" alt="Anyplay 彩色主题的风车"></a>
  <a href="../../assets/screenshots/v123-anyplay-black.png"><img src="../../assets/screenshots/v123-anyplay-black.png" width="32%" alt="Anyplay 黑色主题的土星"></a>
  <a href="../../assets/screenshots/v123-chocolate-night.png"><img src="../../assets/screenshots/v123-chocolate-night.png" width="32%" alt="WYON 巧克力的夜景"></a>
</p>

点数字键上方的按钮可以收起键盘。在方屏掌机上，打开手机菜单时虚拟键盘会自动隐藏。

<details>
<summary>查看另外三款主题和三家运营商的游戏库</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-lollipop-hills.png"><img src="../../assets/screenshots/v123-lollipop-hills.png" width="32%" alt="WYON 棒棒糖的兔子和彩虹"></a>
  <a href="../../assets/screenshots/v123-dolphin.png"><img src="../../assets/screenshots/v123-dolphin.png" width="32%" alt="FLY 天空的海豚"></a>
  <a href="../../assets/screenshots/v123-fever-blue.png"><img src="../../assets/screenshots/v123-fever-blue.png" width="32%" alt="FEVER 经典的飞机"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-wate-games.png"><img src="../../assets/screenshots/v123-wate-games.png" width="32%" alt="在 WATE 中选中潜水艇游戏"></a>
  <a href="../../assets/screenshots/v123-magic-games.png"><img src="../../assets/screenshots/v123-magic-games.png" width="32%" alt="magic 游戏库里的两项收藏"></a>
  <a href="../../assets/screenshots/v123-ez-games.png"><img src="../../assets/screenshots/v123-ez-games.png" width="32%" alt="ez-X 中的三款 J2ME 游戏"></a>
</p>

</details>

## 换设备前转移存档

在游戏内存档并退出，长按游戏库中的游戏，导出 `.wipixsave` 备份。将备份和原游戏文件一起移到新设备。也可以在设置中指定自动备份文件夹。

<p align="center">
  <a href="../../assets/screenshots/v123-night-library.png"><img src="../../assets/screenshots/v123-night-library.png" width="49%" alt="深色游戏库中的运行状态和两项收藏"></a>
  <a href="../../assets/screenshots/v123-forest-info.png"><img src="../../assets/screenshots/v123-forest-info.png" width="49%" alt="森林游戏的详情和存档备份按钮"></a>
</p>

使用虚拟号码的 KTF 游戏需要 0.1.122 或更高版本才能恢复新备份。更新时请直接从 Google Play 升级，不要先卸载应用。

## 游戏无法启动时

如果首次运行时提示重启手机，随后游戏自动关闭，请从游戏库再打开一次同一款游戏。

开启 **Simulate a network connection** 后卡在连接画面时，请退出游戏，在游戏库中长按游戏并选择 **Start once without simulation**。如果游戏必须通过已停服的服务器验证身份、购买或下载内容，可能无法继续。

## 反馈问题

请写明设备型号、Android 和 WIPI-X 版本、游戏版本及出现问题前的操作。反馈会公开显示。请勿上传个人信息、游戏原文件或存档，截图中请遮住游戏名称、图标和游玩画面。

[报告故障](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [按键与设备问题](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [请求支持游戏或投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [其他帮助](../../SUPPORT.md)

<details>
<summary>支持的设备</summary>

系统为 Android 8.0 或更高版本的手机、平板电脑和掌机。

`arm64-v8a` · `armeabi-v7a` · `x86_64`

</details>

[更新记录](../../docs/UPDATES.md) · [测试版说明](../../docs/TESTING.md#english) · [关于 WIPI-X](https://wipix.valiostudio.com/en/about/)

[官网](https://wipix.valiostudio.com/) · [隐私政策](https://wipix.valiostudio.com/privacy/) · [邮件联系](mailto:wipix@valiostudio.com)
