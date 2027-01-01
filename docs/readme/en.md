# WIPI-X

[한국어](../../README.md) · **English** · [日本語](ja.md) · [简体中文](zh-CN.md) · [繁體中文](zh-TW.md)

### An Android emulator for Korean feature phone games

WIPI-X runs WIPI and SKVM games for KTF, LGT and SKT phones, as well as Java games for J2ME MIDP. Import your own legally obtained game files and play offline with a touch keypad or controller. No games are included.

[**Install on Google Play**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [1.0.4 (128) release notes](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.4) · [Official website](https://wipix.valiostudio.com/) · [Compatibility](../../docs/COMPATIBILITY.md) · [Game catalogue](https://wipix.valiostudio.com/en/games/)

| Latest release | Runtimes | Interface |
| :---: | :---: | :---: |
| **1.0.4 (128)** · Android 8.0+<br>arm64-v8a · armeabi-v7a · x86_64 | WIPI Clet · Jlet<br>SKVM · J2ME | DS Lite · DSi<br>2G feature phone |

<p align="center">
  <img src="../../assets/screenshots/library-recent.png" width="32%" alt="Last played above four game cartridges">
  <img src="../../assets/screenshots/playing.png" width="32%" alt="Collecting letters on a forest path with the pink touch keypad">
  <img src="../../assets/screenshots/sky.png" width="32%" alt="FLY Sky with a dolphin wallpaper, a rounded diamond-shaped D-pad and a circular OK key">
</p>

## Download

| Channel | Version | Android and ABIs | Download |
| --- | --- | --- | --- |
| Google Play | 1.0.4 (128) | Android 8.0+ · `arm64-v8a` · `armeabi-v7a` · `x86_64` | [Install or update](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) |

You can install WIPI-X on Android phones, tablets and handhelds. To keep your saves, update through Google Play without uninstalling the app.

[Changelog](../../docs/UPDATES.md) · [Earlier test builds](../../docs/TESTING.md#english) · [Getting started](../../docs/GETTING_STARTED.md#quick-start-in-english)

## Your library

Choose **Add a file** to pick files or **Add games** to import a folder. WIPI-X identifies the game format from the contents, so you can start without choosing a runtime.

| Game files | How to import |
| --- | --- |
| `.zip` · `.jar` · `.wipix` | Leave single-game ZIPs intact. A standalone JAR works too. |
| `.jad` + `.jar` | Select the matching pair together from the same folder and storage provider. |
| `.kdf` · `.lgt` · `.kwf` | Select the file directly. WIPI-X checks the contents even if the extension has changed. |

WIPI-X recognizes repacked games, modified resources, double-wrapped ZIPs, Korean folder names encoded in CP949, `%XX` CP949 JAD paths and ZIP64/v45 headers. It automatically rechecks previously unidentified KTF and LGT packages in your library. If an import fails, the message identifies problems such as encryption, file damage, multiple games in one ZIP or a batch over the size limit.

- **Last played** shows a thumbnail of your last scene. Switch between grid and list views, search by title or filter by **KTF · LGT · SKT · J2ME · WIPI**. Tap a game to play or press and hold it to add a favorite or open **Game details**.
- Tap a date in **Play time** to open the **Daily play diary**. Pick a day on the calendar to see time spent on each game. Tap a game still in your library to return to its details.
- Open the **photo album** under **Game details → My screenshots**. Use the arrows to browse and tap a photo to zoom in or out. Lossless PNG originals go to `Pictures/WIPI-X/` on Android 10 and later, or the app’s own Pictures folder on earlier versions.
- Use **Game details → Save backup** to export a `.wipixsave` file or restore one to the same edition. When moving to another device, take the original game file with you.
- In **Settings → Automatic save backup**, use Android’s folder picker (SAF) to select a folder on the device or SD card. WIPI-X backs up changed saves when you exit normally.
- Tap **Copy diagnostics with SHA-256** in **Game details** to identify your edition without sending the game file.

<p align="center">
  <img src="../../assets/screenshots/game-detail.png" width="32%" alt="Game details with links to backups, screenshots and play time">
  <img src="../../assets/screenshots/photo-album.png" width="32%" alt="A sunset flight in My screenshots">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="Three-tab pause menu (Quick, Keypad, More) with Resume at the top">
</p>

On tablets, the last game appears on the left and the library on the right. During play, the pause menu opens between the two sets of keys.

<p align="center">
  <img src="../../assets/screenshots/tb-library-recent.png" width="48%" alt="Last played and the game library on a tablet">
  <img src="../../assets/screenshots/tb-pause-unified.png" width="48%" alt="Tablet pause menu between the side keys">
</p>

## 2G feature phone mode

Choose **Settings → App appearance → 2G feature phone**. Return to the same menu to switch back to DS Lite or DSi at any time.

| Feature | How it works |
| --- | --- |
| Six phone themes | FLY Sky · WYON Lollipop · Anyplay Black GUI<br>Anyplay Color · WYON Chocolate · FEVER Classic<br>Choose a **Phone theme** and set **Keypad skin** to **Auto** to match it. |
| Three carrier portals | Choose WATE (wPlayon), magic (w) or ez-X (OX) under **Library theme**.<br>Each opens the same collection, independently of your phone theme. |
| Keypad navigation | Use the keypad from startup through the portal to launch a game.<br>On the idle screen, ↑ opens the menu, ← the inbox, → the library and ↓ play time.<br>Press `1–9` to launch the game with that number on the current page. |
| Folding keypad | Fold the keypad to fit more rows on screen.<br>On 1:1 handhelds, the keypad hides automatically in phone menus. |
| Standby note | Add a short message or set a D-Day countdown to a date you choose. |
| Inbox | Check live update notices in the inbox and read multi-line release notes offline. |
| In-game 2G status bar | Sync KTF signal and battery indicators.<br>Show them automatically in the bezel, overlay the top 20 pixels of the game or turn them off. |

Open **Find game → Consonant Dial Find**. For 달빛, enter `67` for the initial consonants ㄷ and ㅂ on the Korean Cheonjiin keypad. For GAME, enter `4263`. Choose **Results → Library options** to play or open the photo album.

<p align="center">
  <img src="../../assets/screenshots/2g-wate-gamebox.png" width="32%" alt="WATE game list and carrier filters">
  <img src="../../assets/screenshots/2g-dial-find.png" width="32%" alt="Consonant Dial Find showing a match for 67">
  <img src="../../assets/screenshots/2g-options-album.png" width="32%" alt="Library options with My screenshots and Copy diagnostics with SHA-256">
</p>

<p align="center">
  <img src="../../assets/screenshots/2g-menu.png" width="32%" alt="2G feature phone 3x3 menu with WIPI library selected">
  <img src="../../assets/screenshots/2g-inbox-list.png" width="32%" alt="2G inbox list with release announcements">
  <img src="../../assets/screenshots/2g-inbox-multiline.png" width="32%" alt="Multi-line release notes view in the 2G inbox">
</p>

### Phone themes

<p align="center">
  <img src="../../assets/screenshots/sky.png" width="32%" alt="FLY Sky with a dolphin wallpaper, a rounded diamond-shaped D-pad and a circular OK key">
  <img src="../../assets/screenshots/lollipop.png" width="32%" alt="WYON Lollipop with cherry blossoms and pearl keys">
  <img src="../../assets/screenshots/black-gui.png" width="32%" alt="Anyplay Black GUI with a ringed planet and angular D-pad">
</p>

<p align="center">
  <img src="../../assets/screenshots/color.png" width="32%" alt="Windmill on the coast in Anyplay Color">
  <img src="../../assets/screenshots/chocolate.png" width="32%" alt="Night skyline and red arrows in WYON Chocolate">
  <img src="../../assets/screenshots/classic.png" width="32%" alt="Biplane at sunset in FEVER Classic">
</p>

## Controls, display and appearance

### Fullscreen and Display filter (LCD shader)

- **Fullscreen** automatically hides the status and navigation bars in portrait and landscape. On Android 15–17, the bezel accommodates the camera cutout.
- Open **Settings → Screen & keypad → Display filter (LCD shader)** or cycle **Display filter** in the pause menu to choose from 8 shaders. The top row shows **Sharp pixels**, **Pixel grid** and **Classic STN**; the middle row shows **TFT RGB subpixel (LCD3x)**, **Scanlines** and **Mono dot matrix (DMG)**. The picker also previews **Smooth** and **Retro backlit LCD**.

<p align="center">
  <img src="../../assets/screenshots/filter-sharp.png" width="32%" alt="Forest path with Sharp pixels">
  <img src="../../assets/screenshots/filter-dotgrid.png" width="32%" alt="Forest path with Pixel grid">
  <img src="../../assets/screenshots/filter-stn.png" width="32%" alt="Forest path with Classic STN">
</p>

<p align="center">
  <img src="../../assets/screenshots/filter-tftrgb.png" width="32%" alt="Forest path with TFT RGB subpixel (LCD3x)">
  <img src="../../assets/screenshots/filter-scanlines.png" width="32%" alt="Forest path with Scanlines">
  <img src="../../assets/screenshots/filter-dmg.png" width="32%" alt="Forest path with Mono dot matrix (DMG)">
</p>

<p align="center">
  <img src="../../assets/screenshots/lcd-filter-picker.png" width="32%" alt="Display filter (LCD shader) picker with live preview for all 8 modes">
  <img src="../../assets/screenshots/filter-backlit.png" width="32%" alt="Forest path with Retro backlit LCD">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="Three-tab pause menu with speed, game sound mute, screen scaling, and display filter">
</p>

### Pause menu, speed and touch keypad

- **Pause** is organized into three tabs (**Quick · Keypad · More**) with **Resume** pinned at the top. Switch quick **Speed · 1×**, **Game sound** mute (game audio coexists with music apps), **Screen scale** (Fit · Fill Vertical · Integer), and **Display filter** under **Quick**, and open **Screenshot** or **Photo album** under **More**.
- **Portrait layouts** include Classic, Split, Large, Digits and Overlay. Open **Settings → Screen & keypad → Move & resize** to place and size individual keys. Portrait and landscape layouts are saved separately.
- In **landscape play**, fine-tune side keypad size from `50%` to `130%` directly in the **Keypad** tab or **Settings → Screen & keypad**, and use **Fill Vertical** for full vertical screen height without stretching. Place keys on either side or over the game, and adjust vibration and opacity; even at `0%` opacity, keys still respond to touch.

### Korean input and virtual network

- **Korean text input** in KTF, LGT, SKT, WIPI Java and J2ME games lets you switch between the system keyboard (IME) and the Cheonjiin keypad.
- **Virtual network → Turn on once** in the pause menu answers subsequent connection checks locally for this session. Enabling it even once skips the automatic folder backup on exit. You can still save in the game and export a manual backup.

### Physical controllers and retro handhelds

Open **Settings → Key mapping** and select **All games** or **Choose game**. The live guide under **All keys** shows the controller buttons and keyboard keys assigned to each phone key, including hidden keys and Pause.

<p align="center">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="Three-tab pause menu (Quick, Keypad, More) with Resume at the top">
  <img src="../../assets/screenshots/virtual-network.png" width="32%" alt="Confirmation to turn on Virtual network for one session">
  <img src="../../assets/screenshots/all-keys-guide.png" width="32%" alt="All keys with OK selected, showing the A button, D-pad center and Enter keys">
</p>

Select **5**, choose **Assign**, then press and release **X** on your controller. Save, open **Test keys** and press **X** again. The display should show **X → 5**.

<p align="center">
  <img src="../../assets/screenshots/map-five.png" width="32%" alt="Number 5 selected on the phone keypad">
  <img src="../../assets/screenshots/assign-x.png" width="32%" alt="Confirmation to move X from the left soft key to 5">
  <img src="../../assets/screenshots/test-x.png" width="32%" alt="Test keys showing controller button X registering as game key 5">
</p>

<details>
<summary>Reuse a preset or restore global settings</summary>

Choose **New preset** to copy the current mapping for use in other games. Select **Reset → Follow global settings** to pick up future changes to the global mapping.

<p align="center">
  <img src="../../assets/screenshots/choose-game.png" width="32%" alt="Games with their own presets or global settings">
  <img src="../../assets/screenshots/presets.png" width="32%" alt="Follow global settings and built-in presets">
  <img src="../../assets/screenshots/reset.png" width="32%" alt="Choose global settings, the original keys, or the standard preset">
</p>

**Apply globally** keeps per-game assignments. To clear them too, check the option and review the number of affected games under **Apply to all games**. Saved presets remain available.

<p align="center">
  <img src="../../assets/screenshots/common.png" width="32%" alt="Set a global preset and keep per-game selections">
  <img src="../../assets/screenshots/apply-all.png" width="32%" alt="Apply to all games, including one game with its own preset">
  <img src="../../assets/screenshots/confirm-all.png" width="32%" alt="Saved presets are kept when clearing game overrides">
</p>

</details>

- **In the library**, move the blue outline with the D-pad or left stick. Press **A** to play or hold it for options. In the album, press left or right to browse and **A** to zoom in or out.
- **When the last controller disconnects**, WIPI-X pauses the game so you can continue with the touch keypad.

<p align="center">
  <img src="../../assets/screenshots/rg-dpad-cursor.png" width="32%" alt="Grid cursor around a gold favorite cartridge">
  <img src="../../assets/screenshots/rg-list-cursor.png" width="32%" alt="D-pad selection on the second row in List view">
  <img src="../../assets/screenshots/rg-photo-album.png" width="32%" alt="Photo viewer with previous and next controls on a handheld">
</p>

Open **Keypad settings → Touch test → Show keys** to reveal the positions of transparent keys.

<p align="center">
  <img src="../../assets/screenshots/hidden.png" width="48%" alt="Touch test on a square screen with invisible side keys">
  <img src="../../assets/screenshots/reveal.png" width="48%" alt="Reveal the positions of hidden keys">
</p>

Before setting up **Daijishō, ES-DE, Beacon or Pegasus**, run the game once from your WIPI-X library. Launches from individual apps have yet to be verified. [Handheld and controller setup](../../docs/HANDHELDS.md#english)

## Platform catalogue

| Platform | Supported features |
| --- | --- |
| Android 8.0+ | `arm64-v8a` · `armeabi-v7a` · `x86_64` |
| KTF WIPI | Native Clet and WIPI Java Jlet. Since 0.1.122, newly started games receive a virtual phone number. |
| LGT WIPI | Native Clet and WIPI Java Jlet. Bundled resources stay read-only and separate from save data. |
| SKT | SKVM and WIPI Java runtimes |
| J2ME MIDP 1.0 / 2.0 | Standalone `.jar` or a matching `.jad` + `.jar` pair |
| 3D graphics | JSR-184 M3G · Mascot Capsule v3 |
| Audio | SMAF (MMF) · WAV / ADPCM · SMF MIDI · Tone |

### Important distinctions

- **Editions.** The same title can behave differently by carrier and file contents. Use the SHA-256 digest to identify the edition. OMA DRM, carrier certificates and subscriber authentication checks still apply.
- **Roadmap.** SKT WIPI Native Clet is deferred to 1.x or 2.0. SKT GVM / GNEX and KTF BREW are planned for 2.0. None of these runtimes is available in this release.
- **Saves.** Use the game’s own save function. WIPI-X 1.0 has no Quick Save. Export and restore `.wipixsave` files or enable automatic folder backups through SAF. Restore KTF backups that use a virtual number with version 0.1.122 or later.

[Compatibility by edition](../../docs/COMPATIBILITY.md) · [Game catalogue](https://wipix.valiostudio.com/en/games/) · [Earlier test results](../../docs/COMPATIBILITY.md#english)

## Devices in action

<table>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/play-wide.png" width="48%" alt="Landscape play with side keys at 60% opacity">
      <img src="../../assets/screenshots/wide-assign.png" width="48%" alt="Confirming X as 5 for this game in landscape"><br>
      <b>Phone in landscape · Side keys and per-game mapping</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/rg-library-recent.png" width="32%" alt="Last played and the library on a square handheld">
      <img src="../../assets/screenshots/rg-play-dotgrid.png" width="32%" alt="Underwater game with the pixel grid on a retro console">
      <img src="../../assets/screenshots/rg-pause-unified.png" width="32%" alt="Handheld pause menu between the side keys"><br>
      <b>1:1 handheld · Last played, Pixel grid and the pause menu</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/tb-library-recent.png" width="48%" alt="Last played and the game library on a tablet">
      <img src="../../assets/screenshots/tb-pause-unified.png" width="48%" alt="Tablet pause menu between the side keys"><br>
      <b>Tablet · Library and pause menu</b>
    </td>
  </tr>
</table>

The original demo games shown here were created for these screenshots and are not bundled with WIPI-X.

## Getting started

1. [Install WIPI-X from Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) on a device running Android 8.0 or later.
2. Choose **Add a file** and select your `.zip`, `.jar`, `.jad` + `.jar` pair, `.wipix`, `.kdf`, `.lgt` or `.kwf`.
3. Launch a game and adjust the keypad, LCD filter and controller. For the phone menus, choose **Settings → App appearance → 2G feature phone**.
4. Save in the game and exit. Export a `.wipixsave` file or select a folder with the SAF picker under **Automatic save backup**.

[Getting started](../../docs/GETTING_STARTED.md#quick-start-in-english) · [Compatibility](../../docs/COMPATIBILITY.md) · [Handhelds and controllers](../../docs/HANDHELDS.md#english) · [RetroBook guides](https://retrobook.valiostudio.com/)

## Troubleshooting and feedback

- If a game **asks you to restart the phone** on first launch and then closes, open it again from your library.
- If a **connection error** blocks play, turn on the virtual network for this session and retry. If the game never retries, choose **Game details → Turn on Virtual network once** before starting. Sign-in, payments, score submissions and downloads require the original server.
- To **identify the edition**, choose **Copy diagnostics with SHA-256** in **Game details** or the 2G **Library options**. Review the copied text before posting.

Include the device model, Android and WIPI-X versions, game title, carrier and edition, steps to reproduce, expected behavior and actual result. Reports are public. Leave out personal details, game files and saves. Blur game titles, icons and gameplay in screenshots.

[Report a bug](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [Report a controller issue](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [Request or vote for a game](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [Support](../../SUPPORT.md)

[Changelog](../../docs/UPDATES.md) · [Earlier test builds](../../docs/TESTING.md#english) · [About WIPI-X](https://wipix.valiostudio.com/en/about/) · [Official website](https://wipix.valiostudio.com/) · [Privacy policy](https://wipix.valiostudio.com/privacy/) · [Support email](mailto:wipix@valiostudio.com)
