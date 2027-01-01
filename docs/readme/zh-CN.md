# WIPI-X

[한국어](../../README.md) · [English](en.md) · [日本語](ja.md) · **简体中文** · [繁體中文](zh-TW.md)

### 在 Android 上玩韩国功能手机游戏的模拟器

WIPI-X 可以运行韩国 KTF、LGT、SKT 功能手机上的 WIPI、SKVM 游戏和 Java 游戏（J2ME MIDP）。导入你有权使用的游戏文件，就能用触屏键盘或手柄离线游玩。应用不附带游戏。

[**从 Google Play 安装**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [1.0.4 (128) 更新说明](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.4) · [官方网站](https://wipix.valiostudio.com/) · [兼容性说明](../../docs/COMPATIBILITY.md) · [游戏目录](https://wipix.valiostudio.com/en/games/)

| 正式版与系统要求 | 运行环境 | 界面 |
| :---: | :---: | :---: |
| **1.0.4 (128)** · Android 8.0+<br>arm64-v8a · armeabi-v7a · x86_64 | WIPI Clet · Jlet<br>SKVM · J2ME | DS Lite · DSi<br>2G 功能手机 |

<p align="center">
  <img src="../../assets/screenshots/library-recent.png" width="32%" alt="最近玩过的游戏和下方的四张游戏卡带">
  <img src="../../assets/screenshots/playing.png" width="32%" alt="用粉色触屏键盘在林间小路上收集信件">
  <img src="../../assets/screenshots/sky.png" width="32%" alt="FLY Sky 的海豚壁纸、圆角菱形四向键和中央的圆形 OK 键">
</p>

## 下载与更新

| 发布渠道 | 版本 | Android 版本与支持的 ABI | 下载 |
| --- | --- | --- | --- |
| Google Play | 1.0.4 (128) | Android 8.0 及以上 · `arm64-v8a` · `armeabi-v7a` · `x86_64` | [安装或更新](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) |

在 Android 手机、平板电脑或掌机上通过 Google Play 安装。要保留已有存档，请直接从 Google Play 更新，不要先卸载应用。

[更新记录](../../docs/UPDATES.md) · [测试版说明](../../docs/TESTING.md#english) · [入门指南](../../docs/GETTING_STARTED.md#quick-start-in-english)

## 游戏库与存档管理

用 **Add a file** 选择文件，或用 **Add games** 导入整个文件夹。WIPI-X 根据文件内容自动识别游戏格式，无需手动选择运行环境。

| 游戏文件 | 导入方法 |
| --- | --- |
| `.zip` · `.jar` · `.wipix` | 只含一款游戏的 ZIP 可以直接打开，无需解压。单独的 JAR 也可以导入。 |
| `.jad` + `.jar` | 从同一存储位置的同一文件夹中，同时选中配套的两个文件。 |
| `.kdf` · `.lgt` · `.kwf` | 直接选择文件。即使扩展名改过，应用也会检查文件内容。 |

支持识别重新打包或修改过资源的游戏、嵌套两层 ZIP 的游戏包、采用 CP949 编码的韩文文件夹名和 `%XX` JAD 路径以及 ZIP64/v45 文件头。游戏库中此前未能识别的 KTF、LGT 游戏包会自动重新检查。导入失败时，提示会说明原因，例如文件加密或损坏、一个 ZIP 中有多款游戏，或批量导入超出容量限制。

- **最近游玩**（Last played）会显示上次游玩时的画面缩略图。可以切换网格和列表视图，按标题搜索，或按 **KTF · LGT · SKT · J2ME · WIPI** 筛选。点按游戏即可启动，长按可添加到收藏或打开 **Game details**。
- 在 **Play time** 中点按日期，打开游玩日历 **Daily play diary**。选择一天，查看各款游戏当天的游玩时长。点按仍在游戏库中的游戏记录可以返回详情页。
- **相册**位于 **Game details → My screenshots**。用左右箭头翻页，点按照片放大或缩小。无损 PNG 原图在 Android 10 及以上版本中保存到 `Pictures/WIPI-X/`，旧版系统则保存在应用专用的 Pictures 文件夹中。
- **手动备份**时，打开 **Game details → Save backup** 导出 `.wipixsave` 文件，或将备份恢复到同一版本的游戏中。换设备时请一起转移原游戏文件。
- **自动备份**可在 **Settings → Automatic save backup** 中设置。用 Android 文件夹选择器（SAF）选定设备或 SD 卡上的文件夹，正常退出游戏时会自动备份有改动的存档。
- **识别游戏版本**时，在 **Game details** 中点一次 **Copy diagnostics with SHA-256**，就能复制带有文件摘要的诊断信息，无需发送游戏文件。

<p align="center">
  <img src="../../assets/screenshots/game-detail.png" width="32%" alt="游戏详情中的存档备份、相册与游玩时长">
  <img src="../../assets/screenshots/photo-album.png" width="32%" alt="相册里在晚霞中飞行的画面">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="快捷操作·键盘·更多三标签暂停菜单与顶部继续按钮">
</p>

在平板电脑上，左侧显示最近玩过的游戏，右侧显示游戏列表。暂停时，菜单会出现在两侧按键之间。

<p align="center">
  <img src="../../assets/screenshots/tb-library-recent.png" width="48%" alt="平板上的最近游玩记录与游戏库">
  <img src="../../assets/screenshots/tb-pause-unified.png" width="48%" alt="平板上的暂停菜单和两侧按键">
</p>

## 2G 功能手机模式

选择 **Settings → App appearance → 2G feature phone**。随时可以从同一菜单切回 DS Lite 或 DSi 界面。

| 功能 | 用法 |
| --- | --- |
| 6 款主题 | FLY Sky · WYON Lollipop · Anyplay Black GUI<br>Anyplay Color · WYON Chocolate · FEVER Classic<br>选好 **Phone theme** 后，将 **Keypad skin** 设为 **Auto**，键盘会自动匹配主题。 |
| 3 个门户 | 在 **Library theme** 中选择运营商门户 WATE (wPlayon)、magic (w) 或 ez-X (OX)。<br>门户和手机主题可分别设置，三个门户通往同一个游戏库。 |
| 按键操作 | 从开机画面进入门户，再启动游戏，全程都能用按键操作。<br>待机时按 ↑ 打开菜单，← 进入收件箱，→ 打开游戏库，↓ 查看游玩时间。<br>按 `1–9` 可启动当前页面上对应编号的游戏。 |
| 折叠键盘 | 收起键盘后，列表会多显示几行。<br>在 1:1 方屏掌机上，打开手机菜单时键盘会自动隐藏。 |
| 待机留言 | 用 **Standby note** 写一句留言，或设置指定日期的倒计时（D-Day）。 |
| 收件箱 | 在 **Inbox** 中实时接收更新提醒，并以多行正文格式离线阅读更新说明。 |
| 2G 状态栏 | 游戏中同步显示 KTF 信号和电量。<br>可自动放在屏幕边框内、叠加在游戏画面顶部的 20 像素区域，或关闭显示。 |

打开 **Find game → Consonant Dial Find**，按韩文天地人（Cheonjiin）键盘上每个音节的首辅音查找游戏。例如，“달빛”的 ㄷ 和 ㅂ 对应 `67`，英文 GAME 对应 `4263`。通过 **Results → Library options** 可以启动游戏或打开相册。

<p align="center">
  <img src="../../assets/screenshots/2g-wate-gamebox.png" width="32%" alt="WATE 游戏列表与运营商筛选">
  <img src="../../assets/screenshots/2g-dial-find.png" width="32%" alt="天地人键盘输入 67 后的匹配结果">
  <img src="../../assets/screenshots/2g-options-album.png" width="32%" alt="游戏库选项中的相册和含 SHA-256 的诊断复制功能">
</p>

<p align="center">
  <img src="../../assets/screenshots/2g-menu.png" width="32%" alt="2G 功能手机 3x3 菜单中选中 WIPI 游戏库">
  <img src="../../assets/screenshots/2g-inbox-list.png" width="32%" alt="显示版本更新消息的 2G 收件箱列表">
  <img src="../../assets/screenshots/2g-inbox-multiline.png" width="32%" alt="在 2G 收件箱中以多行正文阅读更新内容">
</p>

### 手机主题

<p align="center">
  <img src="../../assets/screenshots/sky.png" width="32%" alt="FLY Sky 的海豚壁纸、圆角菱形四向键和中央的圆形 OK 键">
  <img src="../../assets/screenshots/lollipop.png" width="32%" alt="WYON Lollipop 的樱花壁纸和珍珠色按键">
  <img src="../../assets/screenshots/black-gui.png" width="32%" alt="Anyplay Black GUI 的行星壁纸和方形方向键">
</p>

<p align="center">
  <img src="../../assets/screenshots/color.png" width="32%" alt="Anyplay Color 的海边风车">
  <img src="../../assets/screenshots/chocolate.png" width="32%" alt="WYON Chocolate 的夜景和红色方向键">
  <img src="../../assets/screenshots/classic.png" width="32%" alt="FEVER Classic 的夕阳和双翼飞机">
</p>

## 操作、显示与外观设置

### 全屏与 Display filter (LCD shader)

- **全屏模式**下，横屏和竖屏都会自动隐藏状态栏与导航栏。Android 15–17 上会根据前置摄像头开孔的位置调整边框。
- 在 **Settings → Screen & keypad → Display filter (LCD shader)** 或暂停菜单的 **Display filter** 中可切换 8 款滤镜。上排从左到右是 **Sharp pixels**、**Pixel grid**、**Classic STN**，中排从左到右是 **TFT RGB subpixel (LCD3x)**、**Scanlines**、**Mono dot matrix (DMG)**；选择界面还提供 **Smooth** 与 **Retro backlit LCD** 实时预览。

<p align="center">
  <img src="../../assets/screenshots/filter-sharp.png" width="32%" alt="清晰像素滤镜下的森林小路">
  <img src="../../assets/screenshots/filter-dotgrid.png" width="32%" alt="带 2G 点阵的森林小路">
  <img src="../../assets/screenshots/filter-stn.png" width="32%" alt="经典 STN 滤镜下的森林小路">
</p>

<p align="center">
  <img src="../../assets/screenshots/filter-tftrgb.png" width="32%" alt="应用 TFT RGB subpixel (LCD3x) 的森林小路">
  <img src="../../assets/screenshots/filter-scanlines.png" width="32%" alt="应用扫描线滤镜的森林小路">
  <img src="../../assets/screenshots/filter-dmg.png" width="32%" alt="应用单色点阵 DMG 滤镜的森林小路">
</p>

<p align="center">
  <img src="../../assets/screenshots/lcd-filter-picker.png" width="32%" alt="8 款 Display filter (LCD shader) 实时预览与选择列表">
  <img src="../../assets/screenshots/filter-backlit.png" width="32%" alt="应用复古背光 LCD 滤镜的森林小路">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="整合倍速、游戏静音、画面缩放与滤镜的三标签暂停菜单">
</p>

### 暂停菜单、倍速与触屏键盘

- **暂停菜单**分为 **Quick · Keypad · More** 三个标签页，顶部固定 **Resume** 返回游戏。可在 **Quick** 中直接切换 **Speed · 1×**、**Game sound** 静音（可与音乐应用同时播放）、画面比例（Fit · Fill Vertical · Integer）与 **Display filter**，在 **More** 中打开 **Screenshot** 与 **Photo album**。
- **竖屏键盘**有 Classic、Split、Large、Digits、Overlay 五种布局。打开 **Settings → Screen & keypad → Move & resize** 调整单个按键的位置和大小。横竖屏布局分别保存。
- **横屏游玩**时，可在 **Keypad** 标签或 **Settings → Screen & keypad** 中将两侧键盘缩放微调至 `50%–130%`，并使用 **Fill Vertical** 铺满纵向画面。按键可放两侧或叠加在画面上，不透明度设为 `0%` 仍可触控操作。

### 韩文输入与虚拟通信

- **输入韩文**时，KTF、LGT、SKT、WIPI Java 和 J2ME 游戏可在系统输入法（IME）与天地人键盘之间切换。
- 在暂停菜单选择 **Virtual network → Turn on once**，后续的连接检查由本机响应，仅本次运行有效。只要开启过一次，退出时就会跳过本次文件夹自动备份。仍可在游戏内存档并手动导出备份。

### 实体按键与复古掌机

打开 **Settings → Key mapping**，选 **All games** 设置通用映射，或选 **Choose game** 单独设置某款游戏。**All keys** 会实时显示各个手机按键对应的手柄按钮和键盘按键，包括隐藏键和暂停键。

<p align="center">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="快捷操作·键盘·更多三标签暂停菜单与顶部继续按钮">
  <img src="../../assets/screenshots/virtual-network.png" width="32%" alt="仅为本次运行开启虚拟通信的确认窗口">
  <img src="../../assets/screenshots/all-keys-guide.png" width="32%" alt="在全部按键列表中选中确认键，可见对应的 A 键、方向键中央和回车键">
</p>

选中数字 **5**，点 **Assign**，再按下并松开手柄的 **X** 键。保存后打开 **Test keys**，再按一次 **X**，就能看到 **X → 5**。

<p align="center">
  <img src="../../assets/screenshots/map-five.png" width="32%" alt="在手机键盘上选中数字 5">
  <img src="../../assets/screenshots/assign-x.png" width="32%" alt="确认将 X 从左菜单改为数字 5">
  <img src="../../assets/screenshots/test-x.png" width="32%" alt="按键测试显示手柄的 X 键被识别为游戏中的数字 5">
</p>

<details>
<summary>重复使用预设或恢复通用设置</summary>

用 **New preset** 复制当前按键映射，供其他游戏使用。选择 **Reset → Follow global settings** 后，这款游戏会跟随通用设置的后续变更。

<p align="center">
  <img src="../../assets/screenshots/choose-game.png" width="32%" alt="独立预设与跟随通用设置的游戏">
  <img src="../../assets/screenshots/presets.png" width="32%" alt="跟随通用设置与内置预设">
  <img src="../../assets/screenshots/reset.png" width="32%" alt="选择通用设置、创建时按键或标准预设">
</p>

**Apply globally** 会保留各款游戏的独立设置。要一并清除独立设置，请勾选相应选项，再通过 **Apply to all games** 确认受影响的游戏数量。已保存的预设会保留。

<p align="center">
  <img src="../../assets/screenshots/common.png" width="32%" alt="仅应用通用预设，保留独立设置">
  <img src="../../assets/screenshots/apply-all.png" width="32%" alt="包括一个独立设置在内，应用到所有游戏">
  <img src="../../assets/screenshots/confirm-all.png" width="32%" alt="移除独立设置前确认保留已存预设">
</p>

</details>

- 在**游戏库**中，用十字键或左摇杆移动蓝色选框。短按 **A** 启动游戏，长按打开选项。在相册里按左右键翻页，按 **A** 放大或缩小。
- **最后一个手柄断开连接时**，游戏会自动暂停。可以切换到触屏键盘继续游玩。

<p align="center">
  <img src="../../assets/screenshots/rg-dpad-cursor.png" width="32%" alt="网格中选中金色收藏卡带的光标">
  <img src="../../assets/screenshots/rg-list-cursor.png" width="32%" alt="十字键选中的列表第二行">
  <img src="../../assets/screenshots/rg-photo-album.png" width="32%" alt="掌机相册的上一张和下一张按钮">
</p>

通过 **Keypad settings → Touch test → Show keys** 可以查看透明按键的位置。

<p align="center">
  <img src="../../assets/screenshots/hidden.png" width="48%" alt="方形屏幕上隐藏两侧按键后测试触控">
  <img src="../../assets/screenshots/reveal.png" width="48%" alt="查看隐藏按键的位置">
</p>

设置 **Daijishō、ES-DE、Beacon、Pegasus** 等外部启动器之前，请先从 WIPI-X 游戏库启动一次游戏。各启动器的实际启动效果尚未逐一验证。[掌机和手柄设置](../../docs/HANDHELDS.md#english)

## 支持的平台与运行环境

| 平台 | 支持范围 |
| --- | --- |
| Android 8.0 及以上 | `arm64-v8a` · `armeabi-v7a` · `x86_64` |
| KTF WIPI | 原生 Clet 和 WIPI Java Jlet。从 0.1.122 起，首次运行的游戏会获得虚拟手机号码。 |
| LGT WIPI | 原生 Clet 和 WIPI Java Jlet。游戏自带资源以只读方式打开，与存档数据分开。 |
| SKT | SKVM 和 WIPI Java 运行环境 |
| J2ME MIDP 1.0 / 2.0 | 单独的 `.jar` 或配套的 `.jad` + `.jar` |
| 3D 图形 | JSR-184 M3G · Mascot Capsule v3 |
| 音频 | SMAF (MMF) · WAV / ADPCM · SMF MIDI · Tone |

### 版本区别与限制

- 同名游戏可能因**运营商和游戏版本**不同而表现各异。可用 SHA-256 区分版本。OMA DRM、运营商证书和用户身份验证仍然有效。
- **后续支持计划。** SKT WIPI 原生 Clet 推迟到 1.x 或 2.0，SKT GVM / GNEX 和 KTF BREW 计划在 2.0 支持。当前版本无法运行这些平台的游戏。
- **存档。** 请使用游戏自身的存档功能，WIPI-X 1.0 暂无即时存档功能。可以导出和恢复 `.wipixsave`，或通过 SAF 自动备份到文件夹。使用虚拟号码的 KTF 备份需要 0.1.122 或更高版本才能恢复。

[各版本兼容性](../../docs/COMPATIBILITY.md) · [游戏目录](https://wipix.valiostudio.com/en/games/) · [早期测试结果](../../docs/COMPATIBILITY.md#english)

## 不同设备上的游戏画面

<table>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/play-wide.png" width="48%" alt="横屏游戏，两侧按键不透明度 60%">
      <img src="../../assets/screenshots/wide-assign.png" width="48%" alt="横屏下确认仅为这款游戏将 X 键映射到数字 5"><br>
      <b>手机横屏 · 两侧按键与单款游戏的按键映射</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/rg-library-recent.png" width="32%" alt="方屏掌机上的最近游玩记录和游戏库">
      <img src="../../assets/screenshots/rg-play-dotgrid.png" width="32%" alt="复古游戏机上带点阵效果的海底场景">
      <img src="../../assets/screenshots/rg-pause-unified.png" width="32%" alt="掌机两侧按键之间的暂停菜单"><br>
      <b>1:1 方屏掌机 · 最近游玩、像素网格和暂停菜单</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/tb-library-recent.png" width="48%" alt="平板上的最近游玩记录与游戏库">
      <img src="../../assets/screenshots/tb-pause-unified.png" width="48%" alt="平板上的暂停菜单和两侧按键"><br>
      <b>平板电脑 · 游戏库和暂停菜单</b>
    </td>
  </tr>
</table>

截图中的原创游戏仅供演示，不随应用提供。

## 快速上手

1. 在 Android 8.0 或更高版本的设备上[从 Google Play 安装 WIPI-X](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)。
2. 点 **Add a file**，选择 `.zip`、`.jar`、配套的 `.jad` + `.jar`、`.wipix`、`.kdf`、`.lgt` 或 `.kwf`。
3. 打开游戏，设置键盘、LCD 滤镜和手柄。要使用功能手机菜单，选择 **Settings → App appearance → 2G feature phone**。
4. 在游戏内存档并退出。导出 `.wipixsave`，或在 **Automatic save backup** 中通过 SAF 选择备份文件夹。

[入门指南](../../docs/GETTING_STARTED.md#quick-start-in-english) · [兼容性说明](../../docs/COMPATIBILITY.md) · [掌机和手柄设置](../../docs/HANDHELDS.md#english) · [RetroBook 攻略](https://retrobook.valiostudio.com/)

## 故障排查与反馈

- **首次启动时提示重启手机。** 如果随后游戏自动关闭，请从游戏库再次打开同一款游戏。
- **遇到通信错误。** 在暂停菜单中为本次运行开启虚拟通信，然后重试。如果游戏不会重试，请在启动前选择 **Game details → Turn on Virtual network once**。登录、支付、提交排名和下载仍需原服务器。
- **确认游戏版本。** 在 **Game details** 或 2G 模式的 **Library options** 中选择 **Copy diagnostics with SHA-256**。发布前请先检查复制的内容。

请写明设备型号、Android 和 WIPI-X 版本、游戏名称、运营商和游戏版本、复现步骤、预期结果与实际结果。反馈会公开显示。请勿上传个人信息、游戏原文件或存档，截图中请遮住游戏名称、图标和游玩画面。

[报告故障](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [按键与设备问题](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [请求支持游戏或投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [其他帮助](../../SUPPORT.md)

[更新记录](../../docs/UPDATES.md) · [测试版说明](../../docs/TESTING.md#english) · [关于 WIPI-X](https://wipix.valiostudio.com/en/about/) · [官方网站](https://wipix.valiostudio.com/) · [隐私政策](https://wipix.valiostudio.com/privacy/) · [邮件联系](mailto:wipix@valiostudio.com)
