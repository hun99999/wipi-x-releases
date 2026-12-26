<p align="center">
  <img src="../../assets/wipi-x.png" alt="WIPI-X" width="96" height="96">
</p>

# WIPI-X

[한국어](../../README.md) · [English](en.md) · [日本語](ja.md) · **简体中文** · [繁體中文](zh-TW.md)

**在 Android 上重温当年的功能手机游戏。**

WIPI-X 是 Valio Studio 独立开发的模拟器，能在 Android 手机、平板和掌机上运行韩国 KTF、LGT、SKT 平台的游戏及 Java 游戏（J2ME MIDP）。游戏和存档都在设备本地处理。无需注册，没有广告。请自行准备游戏文件。

[在 Google Play 安装或更新](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [正式版 0.1.123](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123) · [更新记录](../../docs/UPDATES.md) · [兼容性说明](../../docs/COMPATIBILITY.md#english)

| 默认主页 | 2G 手机菜单 | 运营商风格游戏库 |
|:---:|:---:|:---:|
| ![默认主页](../../assets/screenshots/v123-ds.png) | ![2G 手机菜单](../../assets/screenshots/v123-menu.png) | ![运营商风格游戏库](../../assets/screenshots/v123-entry.png) |

_图为方屏掌机上的 0.1.123 韩语界面。以下步骤使用应用内的英文按钮名。_

## 运行第一个游戏

1. 在 Android 8.0 或更高版本的设备上准备好你有权使用的 `.zip`、`.jar` 或 `.wipix` 文件。只含一个游戏的 ZIP 无需解压。
2. 如果游戏库为空，点 **Add a file**。已有游戏时可用 **Add** 选择文件或文件夹。
3. 点按游戏库中的游戏即可启动。长按游戏并选择 **Game details** 可查看详情。同一款游戏的不同运营商版本可能表现不同。找不到游戏时，请将顶部的平台筛选切换为 **All**。

[入门指南](../../docs/GETTING_STARTED.md#quick-start-in-english) · [游戏目录](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略](https://retrobook.valiostudio.com/) · [测试版说明](../../docs/TESTING.md#english)

## 调整画面和操作

- **换成功能手机菜单**
  在 **Settings → App appearance** 选择 **2G Feature Phone Shell**，搭配 6 种手机主题和 3 种运营商风格的游戏库。也可随时切回 DS Lite 或 DSi 主页。
- **腾出更多游戏画面**
  收起数字键，或在暂停菜单中隐藏 2G 状态栏。在方屏掌机上，功能手机菜单会自动隐藏虚拟键盘。
- **移动屏幕按键**
  在 **Settings → Screen & keypad** 分别调整横屏和竖屏的按键位置与大小。不透明度为 0% 时仍可触控。
- **设置实体按键**
  在 **Settings → Key mapping** 中将手柄或键盘的按键映射到手机按键。可以使用通用配置，也可为单个游戏设置。[掌机和手柄指南](../../docs/HANDHELDS.md#english)

在 **Settings** 中可以分别调整触控按键的振动反馈和游戏内振动。

## 保留游戏进度

先在游戏中存档，再正常退出。更新时 **请勿卸载应用**，直接从 Google Play 更新即可。换设备前请长按游戏，导出 `.wipixsave` 备份，并和原游戏文件一起保管。也可以在设置中指定自动备份文件夹。使用虚拟号码的 KTF 游戏若采用新版备份格式，请用 0.1.122 或更高版本恢复。

## 遇到问题时

- **首次启动后游戏自动关闭** 如果游戏提示重启手机后自动关闭，请先回到游戏库，再打开一次同一款游戏。
- **卡在连接界面**　游戏可能在等待已经停运的服务器。如果启用了模拟连接，请退出游戏，在游戏库长按游戏并选择 **Start once without simulation**。需要原服务器验证、购买或下载额外内容的部分可能无法继续。
- **按键与预期不符**　在 **Key mapping** 中测试按键，并检查是否启用了该游戏的专用配置。
- **反馈问题**　请提供设备型号、Android 和 WIPI-X 版本、游戏版本及复现步骤。反馈内容会公开，请勿上传个人信息、游戏文件、存档或私人链接。请遮挡截图中的游戏名称、图标和游戏画面。

[报告故障](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [按键与设备问题](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [请求支持游戏或投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [其他帮助](../../SUPPORT.md)

官方安装和更新仅通过 Google Play 提供。应用内的更新通知也会使用本仓库的[发布记录](https://github.com/hun99999/wipi-x-releases/releases)。支持的 ABI 为 `arm64-v8a`、`armeabi-v7a` 和 `x86_64`。

[官网](https://wipix.valiostudio.com/) · [关于 WIPI-X](https://wipix.valiostudio.com/en/about/) · [隐私政策](https://wipix.valiostudio.com/privacy/) · [邮件联系](mailto:wipix@valiostudio.com)
