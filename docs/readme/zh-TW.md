<p align="center">
  <img src="../../assets/wipi-x.png" alt="WIPI-X" width="96" height="96">
</p>

# WIPI-X

[한국어](../../README.md) · [English](en.md) · [日本語](ja.md) · [简体中文](zh-CN.md) · **繁體中文**

**在 Android 上重溫當年的手機遊戲。**

WIPI-X 是 Valio Studio 獨立開發的模擬器，能在 Android 手機、平板和掌機上執行韓國 KTF、LGT、SKT 平台的遊戲及 Java 遊戲（J2ME MIDP）。遊戲與存檔都在裝置上處理。免註冊，無廣告。請自行準備遊戲檔案。

[從 Google Play 安裝或更新](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [正式版 0.1.123](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123) · [更新紀錄](../../docs/UPDATES.md) · [相容性說明](../../docs/COMPATIBILITY.md#english)

| 預設首頁 | 2G 手機選單 | 電信業者風格遊戲庫 |
|:---:|:---:|:---:|
| ![預設首頁](../../assets/screenshots/v123-ds.png) | ![2G 手機選單](../../assets/screenshots/v123-menu.png) | ![電信業者風格遊戲庫](../../assets/screenshots/v123-entry.png) |

_圖為正方形螢幕掌機上的 0.1.123 韓文介面。以下步驟使用應用程式中的英文按鈕名稱。_

## 開啟第一款遊戲

1. 在搭載 Android 8.0 以上版本的裝置上準備好你有權使用的 `.zip`、`.jar` 或 `.wipix` 檔案。只有一款遊戲的 ZIP 不必解壓縮。
2. 遊戲庫空白時，點選 **Add a file**。已有遊戲時，可以透過 **Add** 選取檔案或資料夾。
3. 輕點遊戲庫中的遊戲即可啟動。長按遊戲並選擇 **Game details** 可查看詳細資料。同一款遊戲的不同電信業者版本可能有不同表現。找不到遊戲時，請將上方的平台篩選條件改回 **All**。

[入門指南](../../docs/GETTING_STARTED.md#quick-start-in-english) · [遊戲目錄](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略](https://retrobook.valiostudio.com/) · [測試版說明](../../docs/TESTING.md#english)

## 自訂畫面與操作方式

- **切換到傳統手機選單**
  在 **Settings → App appearance** 選取 **2G Feature Phone Shell**，自由搭配 6 種手機主題與 3 種電信業者風格的遊戲庫。隨時可切回 DS Lite 或 DSi 首頁。
- **騰出更多遊戲畫面**
  收合數字鍵，或在暫停選單中隱藏 2G 狀態列。正方形螢幕的掌機會自動隱藏傳統手機選單的虛擬鍵盤。
- **移動螢幕按鍵**
  在 **Settings → Screen & keypad** 分別調整直向與橫向的按鍵位置和大小。不透明度為 0% 時仍可觸控。
- **設定實體按鍵**
  在 **Settings → Key mapping** 將控制器或鍵盤上的按鍵對應到手機按鍵。可以共用設定，也能為單一遊戲設定。[掌機與控制器指南](../../docs/HANDHELDS.md#english)

可以在 **Settings** 分別調整觸控按鍵回饋與遊戲中的震動。

## 保留遊戲進度

先在遊戲內存檔，再依正常步驟結束遊戲。更新時 **請勿解除安裝應用程式**，直接從 Google Play 更新即可。更換裝置前，長按遊戲並匯出 `.wipixsave` 備份，與原本的遊戲檔案一起保存。你也可以在設定中指定自動備份資料夾。使用虛擬號碼的 KTF 遊戲若採用新版備份格式，請以 0.1.122 以上版本還原。

## 遇到問題時

- **首次啟動後遊戲自動關閉** 如果遊戲提示重新啟動手機後自動關閉，請先回到遊戲庫，再開啟一次同一款遊戲。
- **停在連線畫面**　遊戲可能正在等待已停止營運的伺服器。若已啟用模擬連線，請結束遊戲，在遊戲庫中長按遊戲並選取 **Start once without simulation**。若需透過原伺服器驗證、購買或下載額外內容，可能無法繼續。
- **按鍵反應與預期不同**　在 **Key mapping** 測試按鍵，並確認遊戲是否使用專屬設定。
- **回報問題**　請提供裝置型號、Android 與 WIPI-X 版本、遊戲版本及重現步驟。回報內容會公開，請勿上傳個人資料、遊戲檔案、存檔或私人連結。請遮住螢幕截圖中的遊戲名稱、圖示與遊玩畫面。

[回報問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [按鍵與裝置問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [提出支援需求或投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [其他協助](../../SUPPORT.md)

官方僅透過 Google Play 提供安裝與更新。應用程式內的更新通知也會使用本儲存庫的[版本紀錄](https://github.com/hun99999/wipi-x-releases/releases)。支援的 ABI 為 `arm64-v8a`、`armeabi-v7a` 與 `x86_64`。

[官方網站](https://wipix.valiostudio.com/) · [關於 WIPI-X](https://wipix.valiostudio.com/en/about/) · [隱私權政策](https://wipix.valiostudio.com/privacy/) · [來信聯絡](mailto:wipix@valiostudio.com)
