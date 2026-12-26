<p align="center">
  <img src="../../assets/wipi-x.png" alt="WIPI-X" width="96" height="96">
</p>

# WIPI-X

[한국어](../../README.md) · **English** · [日本語](ja.md) · [简体中文](zh-CN.md) · [繁體中文](zh-TW.md)

**Play your feature phone games on Android.**

WIPI-X is an independent emulator by Valio Studio for Korean KTF, LGT and SKT games and Java games (J2ME MIDP). It runs on Android phones, tablets and handhelds. Games and saves stay on your device. No account or ads. Bring your own games.

[Install or update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [Current release 0.1.123](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123) · [What changed](../../docs/UPDATES.md) · [Compatibility](../../docs/COMPATIBILITY.md#english)

| Default home | 2G phone menu | Carrier library |
|:---:|:---:|:---:|
| ![Default home](../../assets/screenshots/v123-ds.png) | ![2G phone menu](../../assets/screenshots/v123-menu.png) | ![Carrier library](../../assets/screenshots/v123-entry.png) |

_Korean 0.1.123 interface on a square handheld._

## Open your first game

1. On Android 8.0 or later, choose a `.zip`, `.jar` or `.wipix` file you have permission to use. Keep a ZIP that contains a single game intact.
2. Choose **Add a file** in an empty library. If you already have games, use **Add** to pick a file or a folder.
3. Tap a game in the library to play. To see details, press and hold the game and choose **Game details**. Different carrier editions of the same title can behave differently. If a game is missing, switch the platform filter to **All**.

[Getting started](../../docs/GETTING_STARTED.md#quick-start-in-english) · [Game catalogue](https://wipix.valiostudio.com/en/games/) · [RetroBook guides](https://retrobook.valiostudio.com/) · [Earlier test builds](../../docs/TESTING.md#english)

## Choose how to play

- **Feature phone menus**
  Pick the **2G Feature Phone Shell** option in **Settings → App appearance**. Mix six handset themes with three carrier portals. You can switch back to the default DS Lite or DSi home at any time.
- **Make room for the game**
  Fold the number pad or hide the 2G status bar from the pause menu. On square handhelds, the 2G menus hide the on-screen keypad automatically.
- **Move touch controls**
  Open **Settings → Screen & keypad** to adjust key positions, size and layout in portrait and landscape. Keys still receive touches at 0% opacity.
- **Assign controller buttons**
  In **Settings → Key mapping**, bind a gamepad or keyboard button to a phone key. Use a shared preset or customize one game. [Handheld guide](../../docs/HANDHELDS.md#english)

Adjust touch feedback and in-game vibration separately in **Settings**.

## Keep your progress

Save inside the game and exit normally. **Update in place through Google Play.** Before changing devices or uninstalling, long-press the game, export a `.wipixsave` backup and keep it with the original game file. You can also choose an automatic backup folder in Settings. New KTF backups that use a virtual number require 0.1.122 or later to restore.

## If you get stuck

- **If the game closes on first launch** If the game asks you to restart the phone and then closes, try opening the same game again from the library.
- **Stuck on a connection screen?** Some games wait for a discontinued service. If connection simulation is enabled, exit the game, long-press it in your library and choose **Start once without simulation**. Games that require the original server for authentication, purchases or downloads may have limited functionality.
- **A button does the wrong thing?** Use the key test in **Key mapping** and check for a game-specific preset.
- **Reporting a problem?** Include your device, Android and WIPI-X versions, game edition and steps to reproduce. Issues are public. Keep personal details, game files, saves and private links out of reports. Mask game titles, icons and gameplay in screenshots.

[Report a bug](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [Report a controller issue](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [Request or vote for a game](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [Support](../../SUPPORT.md)

Official installs and updates are available only through Google Play. The app reads [releases](https://github.com/hun99999/wipi-x-releases/releases) from this repository to announce updates. Supported ABIs are `arm64-v8a`, `armeabi-v7a` and `x86_64`.

[Website](https://wipix.valiostudio.com/) · [About WIPI-X](https://wipix.valiostudio.com/en/about/) · [Privacy](https://wipix.valiostudio.com/privacy/) · [Contact](mailto:wipix@valiostudio.com)
