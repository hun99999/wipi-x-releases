# WIPI-X

[한국어](../../README.md) · [English](en.md) · [日本語](ja.md) · **简体** · [繁體](zh-TW.md)

WIPI-X 是一款安卓模拟器，可以运行韩国 KTF、LGT、SKT 的功能手机游戏和 Java 游戏（J2ME MIDP）。游戏文件和存档都保存在本机。

[**从 Google Play 安装**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [0.1.123 版本说明](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123)

<p align="center">
  <a href="../../assets/screenshots/v123-ds.png"><img src="../../assets/screenshots/v123-ds.png" width="49%" alt="DS Lite 游戏库和添加文件按钮"></a>
  <a href="../../assets/screenshots/v123-night-flight.png"><img src="../../assets/screenshots/v123-night-flight.png" width="49%" alt="用两侧的按键控制夜空中的飞机"></a>
</p>

## 添加游戏

应用不附带游戏。在空白游戏库中点 **Add a file**，选择自己的 `.zip`、`.jar` 或 `.wipix` 文件。只含一款游戏的 ZIP 可以直接打开，无需解压。

添加第一款游戏后，还可以通过 **Add** 选择文件夹。轻点游戏即可开始，长按后选择 **Game details** 可以查看详情。

[入门指南](../../docs/GETTING_STARTED.md#quick-start-in-english) · [兼容性说明](../../docs/COMPATIBILITY.md#english) · [游戏目录](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略](https://retrobook.valiostudio.com/)

## 切换到功能手机菜单

打开 **Settings → App appearance → Turn on the 2G feature phone shell**，分别选择手机主题和运营商游戏库。喜欢的手机菜单可以搭配另一家运营商的游戏库。

<p align="center">
  <a href="../../assets/screenshots/v123-appearance.png"><img src="../../assets/screenshots/v123-appearance.png" width="32%" alt="手机模式和亮度设置"></a>
  <a href="../../assets/screenshots/v123-phone.png"><img src="../../assets/screenshots/v123-phone.png" width="32%" alt="Anyplay 待机画面和数字键盘"></a>
  <a href="../../assets/screenshots/v123-keypad.png"><img src="../../assets/screenshots/v123-keypad.png" width="32%" alt="带虚拟十字键的 2G 菜单"></a>
</p>

点数字键上方的按钮可以收起键盘。在方屏掌机上，打开手机菜单时虚拟键盘会自动隐藏。

<details>
<summary>查看 6 种手机主题和 3 种运营商游戏库</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-menu.png"><img src="../../assets/screenshots/v123-menu.png" width="32%" alt="Anyplay Color 图标菜单"></a>
  <a href="../../assets/screenshots/v123-anyplay-black.png"><img src="../../assets/screenshots/v123-anyplay-black.png" width="32%" alt="Anyplay Black GUI 土星壁纸"></a>
  <a href="../../assets/screenshots/v123-wyon-chocolate.png"><img src="../../assets/screenshots/v123-wyon-chocolate.png" width="32%" alt="带红色选框的 WYON Chocolate 菜单"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-wyon-lollipop.png"><img src="../../assets/screenshots/v123-wyon-lollipop.png" width="32%" alt="WYON Lollipop 待机画面"></a>
  <a href="../../assets/screenshots/v123-fly.png"><img src="../../assets/screenshots/v123-fly.png" width="32%" alt="FLY Sky 列表菜单"></a>
  <a href="../../assets/screenshots/v123-fever.png"><img src="../../assets/screenshots/v123-fever.png" width="32%" alt="FEVER Classic 飞机壁纸"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-entry.png"><img src="../../assets/screenshots/v123-entry.png" width="32%" alt="WATE wPlayon 游戏库"></a>
  <a href="../../assets/screenshots/v123-magic.png"><img src="../../assets/screenshots/v123-magic.png" width="32%" alt="magic Multi-Box 游戏库"></a>
  <a href="../../assets/screenshots/v123-ez-x.png"><img src="../../assets/screenshots/v123-ez-x.png" width="32%" alt="ez-X OX 游戏库"></a>
</p>

</details>

## 调整屏幕按键和手柄映射

在 **Settings → Screen & keypad → Move & resize** 中移动按键或调整大小。横屏和竖屏的布局分别保存。不透明度为 0% 时，原来的按键位置仍能响应触摸。

在 **Settings → Key mapping** 中设置手柄或键盘。点 **Test keys**，按下十字键右键，就能看到游戏收到的是哪个手机按键。

<p align="center">
  <a href="../../assets/screenshots/v123-move.png"><img src="../../assets/screenshots/v123-move.png" width="32%" alt="选中数字键 5 的布局编辑器"></a>
  <a href="../../assets/screenshots/v123-keymap.png"><img src="../../assets/screenshots/v123-keymap.png" width="32%" alt="手柄通用预设"></a>
  <a href="../../assets/screenshots/v123-test.png"><img src="../../assets/screenshots/v123-test.png" width="32%" alt="按十字键右键后的测试结果"></a>
</p>

[掌机和手柄设置](../../docs/HANDHELDS.md#english)

## 换设备前转移存档

在游戏内存档并退出，长按游戏库中的游戏，导出 `.wipixsave` 备份。将备份和原游戏文件一起移到新设备。也可以在设置中指定自动备份文件夹。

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
