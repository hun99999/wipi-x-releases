# WIPI-X

[한국어](../../README.md) · [English](en.md) · [日本語](ja.md) · [简体](zh-CN.md) · **繁體**

WIPI-X 是一款 Android 模擬器，可以執行韓國 KTF、LGT、SKT 的傳統手機遊戲和 Java 遊戲（J2ME MIDP）。遊戲檔案和存檔都保存在裝置上。

[**從 Google Play 安裝**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [1.0.0 (124) 更新](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.0)

<p align="center">
  <a href="../../assets/screenshots/v123-forest.png"><img src="../../assets/screenshots/v123-forest.png" width="32%" alt="使用直向標準鍵盤在森林裡收集信件"></a>
  <a href="../../assets/screenshots/v123-stars.png"><img src="../../assets/screenshots/v123-stars.png" width="32%" alt="使用左右分開的鍵盤收集夜空中的星星"></a>
  <a href="../../assets/screenshots/v123-reef-phone.png"><img src="../../assets/screenshots/v123-reef-phone.png" width="32%" alt="直向操作潛水艇收集兩顆寶石"></a>
</p>

畫面中的三款範例遊戲專為截圖製作。應用程式未附遊戲。

## 加入遊戲

點選 **Add a file**，選取自己的 `.zip`、`.jar` 或 `.wipix` 檔案。只含一款遊戲的 ZIP 不必解壓縮。如果遊戲附有成對的 `.jad` 和 `.jar`，請在同一個資料夾中同時選取這兩個檔案。

透過 **Add games** 可以匯入整個資料夾。輕點遊戲即可開始遊玩，長按後選擇 **Game details** 可查看詳細資料。

[入門指南](../../docs/GETTING_STARTED.md#quick-start-in-english) · [相容性說明](../../docs/COMPATIBILITY.md#english) · [遊戲目錄](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略](https://retrobook.valiostudio.com/)

<p align="center">
  <a href="../../assets/screenshots/v123-library-titles.png"><img src="../../assets/screenshots/v123-library-titles.png" width="49%" alt="列出三款遊戲和兩項最愛的遊戲庫"></a>
  <a href="../../assets/screenshots/v123-reef.png"><img src="../../assets/screenshots/v123-reef.png" width="49%" alt="在正方形掌機上操縱潛水艇收集寶石"></a>
</p>

## 1.0.0 的全螢幕模式與相簿

全螢幕模式下，直向與橫向都會自動隱藏狀態列和導覽列。在暫停選單點選 **Screenshot**，即可將不含鍵盤的遊戲畫面儲存為 PNG。

開啟 **Game details → My screenshots**，點選圖片即可放大或縮小。在 **Play time** 點選日期，就能查看當天各款遊戲的遊玩時間。開啟 **Key mapping → All keys** 可查看各按鍵對應的控制器按鈕。

<p align="center">
  <a href="../../assets/screenshots/game-detail.png"><img src="../../assets/screenshots/game-detail.png" width="32%" alt="遊戲詳細資料中的存檔備份、相簿與遊玩時間"></a>
  <a href="../../assets/screenshots/photo-album.png"><img src="../../assets/screenshots/photo-album.png" width="32%" alt="相簿中在晚霞裡飛行的畫面"></a>
  <a href="../../assets/screenshots/all-keys-guide.png"><img src="../../assets/screenshots/all-keys-guide.png" width="32%" alt="在所有按鍵清單中選取確認鍵，可見對應的 A 鍵、方向鍵中央和 Enter 鍵"></a>
</p>

## 調整螢幕按鍵與控制器對應

在 **Settings → Screen & keypad → Move & resize** 移動按鍵或調整大小。橫向和直向的配置分開儲存。 選擇 **Overlay** 就能調整按鍵不透明度。即使設成 0%，點選原來的位置仍可操作。

若要橫向遊玩，請在 **Keypad settings** 的進階顯示設定中將遊戲方向設為 **Landscape**。

<p align="center">
  <a href="../../assets/screenshots/v123-reef-wide.png"><img src="../../assets/screenshots/v123-reef-wide.png" width="100%" alt="橫向時位於遊戲兩側的方向鍵和數字鍵"></a>
</p>

在 **Settings → Key mapping** 設定控制器或鍵盤。選取 **Test keys**，按十字鍵的右鍵，即可看到遊戲收到的是哪個手機按鍵。

<details>
<summary>查看控制器按鍵測試</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-keymap.png"><img src="../../assets/screenshots/v123-keymap.png" width="49%" alt="各遊戲共用的控制器按鍵對應"></a>
  <a href="../../assets/screenshots/v123-test.png"><img src="../../assets/screenshots/v123-test.png" width="49%" alt="測試向右的按鍵輸入"></a>
</p>

</details>

在掌機上，用十字鍵或左搖桿移動遊戲庫中的藍框。短按 **A** 啟動遊戲，長按開啟選項。在相簿中，按左右鍵切換圖片，按 **A** 放大或縮小。

<p align="center">
  <a href="../../assets/screenshots/rg-dpad-cursor.png"><img src="../../assets/screenshots/rg-dpad-cursor.png" width="32%" alt="格狀檢視中選取金色最愛卡匣的游標"></a>
  <a href="../../assets/screenshots/rg-list-cursor.png"><img src="../../assets/screenshots/rg-list-cursor.png" width="32%" alt="十字鍵選取的清單第二列"></a>
  <a href="../../assets/screenshots/rg-photo-album.png"><img src="../../assets/screenshots/rg-photo-album.png" width="32%" alt="掌機相簿中的上一張與下一張按鈕"></a>
</p>

設定 Daijishō、ES-DE、Beacon 或 Pegasus 等外部啟動器之前，請先從 WIPI-X 遊戲庫啟動一次要玩的遊戲。

[掌機與控制器設定](../../docs/HANDHELDS.md#english)

## 切換到傳統手機選單

開啟 **Settings → App appearance → 2G feature phone**，只用按鍵就能搜尋並啟動遊戲。手機主題 **Phone theme** 與遊戲庫主題 **Library theme** 可分別設定。

開啟 **Find game → Consonant Dial Find**，輸入「달빛」的開頭子音 ㄷ 和 ㅂ 對應的數字 `67`。英文 GAME 則輸入 `4263`。點選 **Results → Library options** 可啟動遊戲或查看相簿。重新整理收件匣後，收到的更新說明也能離線閱讀。

<p align="center">
  <a href="../../assets/screenshots/2g-dial-find.png"><img src="../../assets/screenshots/2g-dial-find.png" width="49%" alt="天地人鍵盤輸入 67 後的搜尋結果"></a>
  <a href="../../assets/screenshots/2g-options-album.png"><img src="../../assets/screenshots/2g-options-album.png" width="49%" alt="遊戲庫選項中的相簿與含 SHA-256 的診斷資訊複製功能"></a>
</p>

點選數字鍵上方的按鈕即可收合鍵盤。在正方形螢幕的掌機上開啟手機選單時，虛擬鍵盤會自動隱藏。

<details>
<summary>查看全部六款手機主題與三家電信業者的遊戲庫</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-hill.png"><img src="../../assets/screenshots/v123-hill.png" width="32%" alt="Anyplay 彩色主題的風車"></a>
  <a href="../../assets/screenshots/v123-anyplay-black.png"><img src="../../assets/screenshots/v123-anyplay-black.png" width="32%" alt="Anyplay 黑色主題的土星"></a>
  <a href="../../assets/screenshots/v123-chocolate-night.png"><img src="../../assets/screenshots/v123-chocolate-night.png" width="32%" alt="WYON 巧克力的夜景"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-lollipop-hills.png"><img src="../../assets/screenshots/v123-lollipop-hills.png" width="32%" alt="WYON 棒棒糖的兔子和彩虹"></a>
  <a href="../../assets/screenshots/v123-dolphin.png"><img src="../../assets/screenshots/v123-dolphin.png" width="32%" alt="FLY 天空的海豚"></a>
  <a href="../../assets/screenshots/v123-fever-blue.png"><img src="../../assets/screenshots/v123-fever-blue.png" width="32%" alt="FEVER 經典的飛機"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-wate-games.png"><img src="../../assets/screenshots/v123-wate-games.png" width="32%" alt="在 WATE 選取潛水艇遊戲"></a>
  <a href="../../assets/screenshots/v123-magic-games.png"><img src="../../assets/screenshots/v123-magic-games.png" width="32%" alt="magic 遊戲庫中的兩項最愛"></a>
  <a href="../../assets/screenshots/v123-ez-games.png"><img src="../../assets/screenshots/v123-ez-games.png" width="32%" alt="ez-X 中的三款 J2ME 遊戲"></a>
</p>

</details>

## 換機前移轉存檔

在遊戲內存檔並離開，開啟 **Game details → Save backup**，匯出 `.wipixsave` 備份檔。將備份檔和原本的遊戲檔案一起移到新裝置，在同一版本的遊戲中還原。也可在 **Settings → Automatic save backup** 指定自動備份資料夾。

使用虛擬門號的 KTF 遊戲需要 0.1.122 以上版本才能還原新備份。請直接透過 Google Play 更新，保留已安裝的應用程式。

## 遊戲無法啟動時

如果第一次執行時提示要重新啟動手機，接著遊戲便關閉，請從遊戲庫再開啟同一款遊戲。

如果遇到通訊錯誤，請在暫停選單中選擇 **Virtual network → Turn on once**。若遊戲無法重試，請在啟動前從 **Game details** 開啟。登入、付款和下載仍需要原本的伺服器。開啟虛擬通訊後，這次離開遊戲時會略過資料夾自動備份，請在遊戲內存檔。

## 回報問題

若要確認遊戲版本，可使用 **Game details → Copy diagnostics with SHA-256**。

請附上裝置型號、Android 和 WIPI-X 版本、遊戲版本，以及出現問題前的操作步驟。回報內容會公開顯示。請勿上傳個人資訊、遊戲原檔或存檔，截圖中請遮住遊戲名稱、圖示與遊玩畫面。

[回報問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [按鍵與裝置問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [提出支援需求或投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [其他協助](../../SUPPORT.md)

<details>
<summary>支援裝置</summary>

搭載 Android 8.0 以上版本的手機、平板電腦和掌機。

`arm64-v8a` · `armeabi-v7a` · `x86_64`

</details>

[更新紀錄](../../docs/UPDATES.md) · [測試版說明](../../docs/TESTING.md#english) · [關於 WIPI-X](https://wipix.valiostudio.com/en/about/)

[官方網站](https://wipix.valiostudio.com/) · [隱私權政策](https://wipix.valiostudio.com/privacy/) · [來信聯絡](mailto:wipix@valiostudio.com)
