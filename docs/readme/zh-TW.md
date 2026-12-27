# WIPI-X

[한국어](../../README.md) · [English](en.md) · [日本語](ja.md) · [简体](zh-CN.md) · **繁體**

WIPI-X 是一款 Android 模擬器，可以執行韓國 KTF、LGT、SKT 的傳統手機遊戲和 Java 遊戲（J2ME MIDP）。遊戲檔案和存檔都保存在裝置上。

[**從 Google Play 安裝**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [0.1.123 版本說明](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123)

<p align="center">
  <a href="../../assets/screenshots/v123-ds.png"><img src="../../assets/screenshots/v123-ds.png" width="49%" alt="DS Lite 遊戲庫和加入檔案按鈕"></a>
  <a href="../../assets/screenshots/v123-night-flight.png"><img src="../../assets/screenshots/v123-night-flight.png" width="49%" alt="用兩側的按鍵控制夜空中的飛機"></a>
</p>

## 加入遊戲

應用程式未附遊戲。在空白遊戲庫點選 **Add a file**，選取自己的 `.zip`、`.jar` 或 `.wipix` 檔案。只含一款遊戲的 ZIP 可直接開啟，不必解壓縮。

加入第一款遊戲後，也能透過 **Add** 選取資料夾。輕點遊戲即可開始遊玩，長按後選擇 **Game details** 可查看詳細資料。

[入門指南](../../docs/GETTING_STARTED.md#quick-start-in-english) · [相容性說明](../../docs/COMPATIBILITY.md#english) · [遊戲目錄](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略](https://retrobook.valiostudio.com/)

## 切換到傳統手機選單

開啟 **Settings → App appearance → Turn on the 2G feature phone shell**，分別選取手機主題和電信業者的遊戲庫。喜歡的手機選單也能搭配另一家電信業者的遊戲庫。

<p align="center">
  <a href="../../assets/screenshots/v123-appearance.png"><img src="../../assets/screenshots/v123-appearance.png" width="32%" alt="手機模式與亮度設定"></a>
  <a href="../../assets/screenshots/v123-phone.png"><img src="../../assets/screenshots/v123-phone.png" width="32%" alt="Anyplay 待機畫面與數字鍵盤"></a>
  <a href="../../assets/screenshots/v123-keypad.png"><img src="../../assets/screenshots/v123-keypad.png" width="32%" alt="附有虛擬十字鍵的 2G 選單"></a>
</p>

點選數字鍵上方的按鈕即可收合鍵盤。在正方形螢幕的掌機上開啟手機選單時，虛擬鍵盤會自動隱藏。

<details>
<summary>查看 6 種手機主題和 3 種電信業者遊戲庫</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-menu.png"><img src="../../assets/screenshots/v123-menu.png" width="32%" alt="Anyplay Color 圖示選單"></a>
  <a href="../../assets/screenshots/v123-anyplay-black.png"><img src="../../assets/screenshots/v123-anyplay-black.png" width="32%" alt="Anyplay Black GUI 土星桌布"></a>
  <a href="../../assets/screenshots/v123-wyon-chocolate.png"><img src="../../assets/screenshots/v123-wyon-chocolate.png" width="32%" alt="顯示紅色選取框的 WYON Chocolate 選單"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-wyon-lollipop.png"><img src="../../assets/screenshots/v123-wyon-lollipop.png" width="32%" alt="WYON Lollipop 待機畫面"></a>
  <a href="../../assets/screenshots/v123-fly.png"><img src="../../assets/screenshots/v123-fly.png" width="32%" alt="FLY Sky 清單選單"></a>
  <a href="../../assets/screenshots/v123-fever.png"><img src="../../assets/screenshots/v123-fever.png" width="32%" alt="FEVER Classic 飛機桌布"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-entry.png"><img src="../../assets/screenshots/v123-entry.png" width="32%" alt="WATE wPlayon 遊戲庫"></a>
  <a href="../../assets/screenshots/v123-magic.png"><img src="../../assets/screenshots/v123-magic.png" width="32%" alt="magic Multi-Box 遊戲庫"></a>
  <a href="../../assets/screenshots/v123-ez-x.png"><img src="../../assets/screenshots/v123-ez-x.png" width="32%" alt="ez-X OX 遊戲庫"></a>
</p>

</details>

## 調整螢幕按鍵與控制器對應

在 **Settings → Screen & keypad → Move & resize** 移動按鍵或調整大小。橫向和直向的配置分開儲存。即使不透明度為 0%，觸控原本的按鍵位置仍然有效。

在 **Settings → Key mapping** 設定控制器或鍵盤。選取 **Test keys**，按十字鍵的右鍵，即可看到遊戲收到的是哪個手機按鍵。

<p align="center">
  <a href="../../assets/screenshots/v123-move.png"><img src="../../assets/screenshots/v123-move.png" width="32%" alt="選取數字鍵 5 的配置編輯器"></a>
  <a href="../../assets/screenshots/v123-keymap.png"><img src="../../assets/screenshots/v123-keymap.png" width="32%" alt="控制器共用預設"></a>
  <a href="../../assets/screenshots/v123-test.png"><img src="../../assets/screenshots/v123-test.png" width="32%" alt="按下十字鍵右鍵後的測試結果"></a>
</p>

[掌機與控制器設定](../../docs/HANDHELDS.md#english)

## 換機前移轉存檔

在遊戲內存檔並離開，長按遊戲庫中的遊戲，匯出 `.wipixsave` 備份檔。將備份檔和原本的遊戲檔案一起移到新裝置。也可以在設定中指定自動備份資料夾。

使用虛擬門號的 KTF 遊戲需要 0.1.122 以上版本才能還原新備份。請直接透過 Google Play 更新，保留已安裝的應用程式。

## 遊戲無法啟動時

如果第一次執行時提示要重新啟動手機，接著遊戲便關閉，請從遊戲庫再開啟同一款遊戲。

開啟 **Simulate a network connection** 後卡在連線畫面時，請先離開遊戲，再從遊戲庫長按遊戲，選擇 **Start once without simulation**。如果遊戲需要透過已停止服務的伺服器驗證身分、購買或下載內容，可能無法繼續。

## 回報問題

請附上裝置型號、Android 和 WIPI-X 版本、遊戲版本，以及出現問題前的操作步驟。回報內容會公開顯示。請勿上傳個人資訊、遊戲原檔或存檔，截圖中請遮住遊戲名稱、圖示與遊玩畫面。

[回報問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [按鍵與裝置問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [提出支援需求或投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [其他協助](../../SUPPORT.md)

<details>
<summary>支援裝置</summary>

搭載 Android 8.0 以上版本的手機、平板電腦和掌機。

`arm64-v8a` · `armeabi-v7a` · `x86_64`

</details>

[更新紀錄](../../docs/UPDATES.md) · [測試版說明](../../docs/TESTING.md#english) · [關於 WIPI-X](https://wipix.valiostudio.com/en/about/)

[官方網站](https://wipix.valiostudio.com/) · [隱私權政策](https://wipix.valiostudio.com/privacy/) · [來信聯絡](mailto:wipix@valiostudio.com)
