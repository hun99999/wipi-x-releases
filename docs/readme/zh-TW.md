# WIPI-X

[한국어](../../README.md) · [English](en.md) · [日本語](ja.md) · [简体中文](zh-CN.md) · **繁體中文**

### 在 Android 上玩韓國傳統手機遊戲的模擬器

WIPI-X 可以執行韓國 KTF、LGT、SKT 傳統手機上的 WIPI、SKVM 遊戲，以及 Java 遊戲（J2ME MIDP）。匯入你有權使用的遊戲檔案，就能用觸控鍵盤或控制器離線遊玩。應用程式未附遊戲。

[**從 Google Play 安裝**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [1.0.5 (129) 更新說明](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.5) · [官方網站](https://wipix.valiostudio.com/) · [相容性說明](../../docs/COMPATIBILITY.md) · [遊戲目錄](https://wipix.valiostudio.com/en/games/)

| 正式版與系統需求 | 執行環境 | 介面 |
| :---: | :---: | :---: |
| **1.0.5 (129)** · Android 8.0+<br>arm64-v8a · armeabi-v7a · x86_64 | WIPI Clet · Jlet<br>SKVM · J2ME | DS Lite · DSi<br>2G 傳統手機 |

<p align="center">
  <img src="../../assets/screenshots/library-recent.png" width="32%" alt="最近玩過的遊戲和下方的四張遊戲卡匣">
  <img src="../../assets/screenshots/playing.png" width="32%" alt="用粉紅色觸控鍵盤在林間小徑上收集信件">
  <img src="../../assets/screenshots/sky.png" width="32%" alt="FLY Sky 的海豚桌布、圓角菱形四向鍵與中央的圓形 OK 鍵">
</p>

## 下載與更新

| 發行管道 | 版本 | Android 版本與支援的 ABI | 下載 |
| --- | --- | --- | --- |
| Google Play | 1.0.5 (129) | Android 8.0 以上 · `arm64-v8a` · `armeabi-v7a` · `x86_64` | [安裝或更新](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) |

可在 Android 手機、平板電腦或掌機上透過 Google Play 安裝。若要保留原有存檔，請保留已安裝的應用程式，直接透過 Google Play 更新。

[更新紀錄](../../docs/UPDATES.md) · [測試版說明](../../docs/TESTING.md#english) · [入門指南](../../docs/GETTING_STARTED.md#quick-start-in-english)

## 遊戲庫與存檔管理

點選 **Add a file** 選取檔案，或透過 **Add games** 匯入整個資料夾。WIPI-X 會依檔案內容自動辨識遊戲格式，不必手動選擇執行環境。

| 遊戲檔案 | 匯入方式 |
| --- | --- |
| `.zip` · `.jar` · `.wipix` | 只含一款遊戲的 ZIP 可直接開啟，不必解壓縮。也能單獨匯入 JAR。 |
| `.jad` + `.jar` | 從同一儲存位置的同一個資料夾中，一次選取配對的兩個檔案。 |
| `.kdf` · `.lgt` · `.kwf` | 直接選取檔案。即使副檔名改過，也會檢查檔案內容。 |

能辨識重新封裝或修改過資源的遊戲、包了兩層 ZIP 的遊戲檔、以 CP949 編碼的韓文資料夾名稱和 `%XX` JAD 路徑，以及 ZIP64/v45 檔頭。遊戲庫中先前無法辨識的 KTF、LGT 遊戲套件會自動重新檢查。匯入失敗時會提示原因，例如檔案已加密或損毀、同一個 ZIP 內含多款遊戲，或批次匯入超過容量限制。

- **最近遊玩**（Last played）會顯示上次遊玩時的畫面縮圖。可切換格狀與清單檢視，依名稱搜尋，或按 **KTF · LGT · SKT · J2ME · WIPI** 篩選。輕點遊戲即可啟動，長按可加入最愛或開啟 **Game details**。
- 在 **Play time** 點選日期，開啟遊玩日曆 **Daily play diary**。選一天，就能查看當天每款遊戲的遊玩時間。若遊戲仍在遊戲庫中，點選紀錄即可回到詳細資料頁面。
- **相簿**可從 **Game details → My screenshots** 開啟。用左右箭頭切換相片，點選相片即可放大或縮小。無損 PNG 原圖在 Android 10 以上版本會存到 `Pictures/WIPI-X/`，較舊的版本則存在應用程式專用的 Pictures 資料夾。
- **手動備份**時，開啟 **Game details → Save backup** 匯出 `.wipixsave` 檔，或將備份還原到相同版本的遊戲。更換裝置時請一併移轉原本的遊戲檔案。
- **自動備份**可在 **Settings → Automatic save backup** 設定。透過 Android 資料夾選擇器（SAF）指定裝置或 SD 卡上的資料夾，正常離開遊戲時就會備份有變更的存檔。
- **辨識遊戲版本**時，在 **Game details** 點一下 **Copy diagnostics with SHA-256**，即可複製含檔案雜湊值的診斷資訊，無須傳送遊戲檔案。

<p align="center">
  <img src="../../assets/screenshots/game-detail.png" width="32%" alt="遊戲詳細資料中的存檔備份、相簿與遊玩時間">
  <img src="../../assets/screenshots/photo-album.png" width="32%" alt="相簿中在晚霞裡飛行的畫面">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="快捷操作·鍵盤·更多三分頁暫停選單與頂部繼續按鈕">
</p>

平板電腦的左側會顯示最近玩過的遊戲，右側則是遊戲清單。暫停時，選單會出現在兩側按鍵之間。

<p align="center">
  <img src="../../assets/screenshots/tb-library-recent.png" width="48%" alt="平板上的最近遊玩紀錄和遊戲庫">
  <img src="../../assets/screenshots/tb-pause-unified.png" width="48%" alt="平板上的暫停選單與兩側按鍵">
</p>

## 2G 傳統手機模式

選擇 **Settings → App appearance → 2G feature phone**。隨時可從同一個選單切回 DS Lite 或 DSi 介面。

| 功能 | 使用方式 |
| --- | --- |
| 6 款主題 | FLY Sky · WYON Lollipop · Anyplay Black GUI<br>Anyplay Color · WYON Chocolate · FEVER Classic<br>選好 **Phone theme** 後，將 **Keypad skin** 設為 **Auto**，鍵盤會自動搭配主題。 |
| 3 種入口 | 在 **Library theme** 選擇電信業者入口 WATE (wPlayon)、magic (w) 或 ez-X (OX)。<br>入口和手機主題可分開設定，三個入口通往同一個遊戲庫。 |
| 按鍵操作 | 從開機畫面進入電信業者入口，再啟動遊戲，全程都能用按鍵操作。<br>待機時按 ↑ 開啟選單，← 進入收件匣，→ 開啟遊戲庫，↓ 查看遊玩時間。<br>按 `1–9` 即可啟動目前頁面上對應編號的遊戲。 |
| 收合鍵盤 | 收起鍵盤後，清單能多顯示幾列。<br>使用 1:1 方形螢幕掌機時，開啟手機選單就會自動隱藏鍵盤。 |
| 待機留言 | 用 **Standby note** 寫下短短一句話，或顯示距離指定日期的倒數天數（D-Day）。 |
| 收件匣 | 在 **Inbox** 即時接收更新提醒，並以多行內文格式離線閱讀更新說明。 |
| 2G 狀態列 | 遊戲中同步顯示 KTF 訊號與電量。<br>可自動放在螢幕邊框內、疊在遊戲畫面頂端的 20 像素範圍，或關閉顯示。 |

開啟 **Find game → Consonant Dial Find**，用韓文天地人（Cheonjiin）鍵盤輸入每個音節的開頭子音來搜尋遊戲。例如「달빛」的 ㄷ 和 ㅂ 對應 `67`，英文 GAME 則對應 `4263`。從 **Results → Library options** 可以啟動遊戲或開啟相簿。

<p align="center">
  <img src="../../assets/screenshots/2g-wate-gamebox.png" width="32%" alt="WATE 遊戲清單與電信業者篩選">
  <img src="../../assets/screenshots/2g-dial-find.png" width="32%" alt="天地人鍵盤輸入 67 後的搜尋結果">
  <img src="../../assets/screenshots/2g-options-album.png" width="32%" alt="遊戲庫選項中的相簿與含 SHA-256 的診斷資訊複製功能">
</p>

<p align="center">
  <img src="../../assets/screenshots/2g-menu.png" width="32%" alt="2G 傳統手機 3x3 選單中選取 WIPI 遊戲庫">
  <img src="../../assets/screenshots/2g-inbox-list.png" width="32%" alt="顯示版本更新通知的 2G 收件匣清單">
  <img src="../../assets/screenshots/2g-inbox-multiline.png" width="32%" alt="在 2G 收件匣中以多行內文閱讀更新內容">
</p>

### 手機主題

<p align="center">
  <img src="../../assets/screenshots/sky.png" width="32%" alt="FLY Sky 的海豚桌布、圓角菱形四向鍵與中央的圓形 OK 鍵">
  <img src="../../assets/screenshots/lollipop.png" width="32%" alt="WYON Lollipop 的櫻花桌布和珍珠色按鍵">
  <img src="../../assets/screenshots/black-gui.png" width="32%" alt="Anyplay Black GUI 的行星桌布和方形方向鍵">
</p>

<p align="center">
  <img src="../../assets/screenshots/color.png" width="32%" alt="Anyplay Color 的海邊風車">
  <img src="../../assets/screenshots/chocolate.png" width="32%" alt="WYON Chocolate 的夜景和紅色方向鍵">
  <img src="../../assets/screenshots/classic.png" width="32%" alt="FEVER Classic 的夕陽和雙翼飛機">
</p>

## 操作、顯示與外觀設定

### 全螢幕與 Display filter (LCD shader)

- **全螢幕模式**下，直向與橫向都會自動隱藏狀態列和導覽列。Android 15–17 會依前置鏡頭開孔的位置調整邊框。
- 在 **Settings → Screen & keypad → Display filter (LCD shader)** 或暫停選單的 **Display filter** 中可切換 8 種濾鏡。上排由左至右為 **Sharp pixels**、**Pixel grid**、**Classic STN**，中排由左至右為 **TFT RGB subpixel (LCD3x)**、**Scanlines**、**Mono dot matrix (DMG)**；選取畫面也提供 **Smooth** 與 **Retro backlit LCD** 即時預覽。

<p align="center">
  <img src="../../assets/screenshots/filter-sharp.png" width="32%" alt="清晰像素濾鏡下的森林小徑">
  <img src="../../assets/screenshots/filter-dotgrid.png" width="32%" alt="帶有 2G 點陣的森林小徑">
  <img src="../../assets/screenshots/filter-stn.png" width="32%" alt="經典 STN 濾鏡下的森林小徑">
</p>

<p align="center">
  <img src="../../assets/screenshots/filter-tftrgb.png" width="32%" alt="套用 TFT RGB subpixel (LCD3x) 的森林小徑">
  <img src="../../assets/screenshots/filter-scanlines.png" width="32%" alt="套用掃描線濾鏡的森林小徑">
  <img src="../../assets/screenshots/filter-dmg.png" width="32%" alt="套用單色點陣 DMG 濾鏡的森林小徑">
</p>

<p align="center">
  <img src="../../assets/screenshots/lcd-filter-picker.png" width="32%" alt="8 種 Display filter (LCD shader) 即時預覽與選單">
  <img src="../../assets/screenshots/filter-backlit.png" width="32%" alt="套用復古背光 LCD 濾鏡的森林小徑">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="整合倍速、遊戲靜音、畫面縮放與濾鏡的三分頁暫停選單">
</p>

### 暫停選單、遊戲倍速與觸控鍵盤

- **暫停選單**分為 **Quick · Keypad · More** 三個分頁，頂部固定 **Resume** 返回遊戲。可在 **Quick** 中快速切換 **Speed · 1×**、**Game sound** 靜音（可與音樂應用程式同時播放）、畫面比例（Fit · Fill Vertical · Integer）與 **Display filter**，在 **More** 中開啟 **Screenshot** 與 **Photo album**。
- **直向鍵盤**有 Classic、Split、Large、Digits、Overlay 五種配置。開啟 **Settings → Screen & keypad → Move & resize**，調整個別按鍵的位置和大小。橫向與直向的配置會分開儲存。
- **橫向遊玩**時，可在 **Keypad** 分頁或 **Settings → Screen & keypad** 中將兩側鍵盤大小微調至 `50%–130%`，並使用 **Fill Vertical** 填滿縱向畫面。按鍵可放兩側或疊加在畫面上，即使不透明度設為 `0%`，點選原本位置仍可操作。

### 韓文輸入與虛擬通訊

- **輸入韓文**時，KTF、LGT、SKT、WIPI Java 和 J2ME 遊戲可在系統輸入法（IME）與天地人鍵盤之間切換。
- 從暫停選單選擇 **Virtual network → Turn on once**，後續的連線檢查會由裝置在本機回應，只在這次執行時生效。只要開啟過一次，離開遊戲時就會略過這次的資料夾自動備份。仍可在遊戲內存檔並手動匯出備份。

### 實體按鍵與復古掌機

開啟 **Settings → Key mapping**，選擇 **All games** 設定共用按鍵，或選擇 **Choose game** 為單一遊戲設定。**All keys** 會即時顯示各個手機按鍵所對應的控制器按鈕和鍵盤按鍵，包含隱藏鍵和暫停鍵。

<p align="center">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="快捷操作·鍵盤·更多三分頁暫停選單與頂部繼續按鈕">
  <img src="../../assets/screenshots/virtual-network.png" width="32%" alt="僅為本次執行開啟虛擬通訊的確認視窗">
  <img src="../../assets/screenshots/all-keys-guide.png" width="32%" alt="在所有按鍵清單中選取確認鍵，可見對應的 A 鍵、方向鍵中央和 Enter 鍵">
</p>

選取數字 **5**，點選 **Assign**，再按下並放開控制器的 **X** 鍵。儲存後開啟 **Test keys**，再按一次 **X**，就能看到 **X → 5**。

<p align="center">
  <img src="../../assets/screenshots/map-five.png" width="32%" alt="在手機鍵盤上選取數字 5">
  <img src="../../assets/screenshots/assign-x.png" width="32%" alt="確認將 X 從左選單改為數字 5">
  <img src="../../assets/screenshots/test-x.png" width="32%" alt="按鍵測試顯示手把的 X 鍵對應到遊戲中的數字 5">
</p>

<details>
<summary>重複使用預設組合或還原共用設定</summary>

透過 **New preset** 複製目前的按鍵配置，供其他遊戲使用。選擇 **Reset → Follow global settings** 後，日後變更共用設定也會套用到這款遊戲。

<p align="center">
  <img src="../../assets/screenshots/choose-game.png" width="32%" alt="個別預設與套用共用設定的遊戲">
  <img src="../../assets/screenshots/presets.png" width="32%" alt="跟隨共用設定與內建預設">
  <img src="../../assets/screenshots/reset.png" width="32%" alt="選取共用設定、建立時按鍵或標準預設">
</p>

**Apply globally** 會保留各款遊戲的個別設定。若也要解除個別指定，請勾選對應選項，再透過 **Apply to all games** 確認受影響的遊戲數量。已儲存的預設組合會保留。

<p align="center">
  <img src="../../assets/screenshots/common.png" width="32%" alt="僅套用共用預設，保留個別設定">
  <img src="../../assets/screenshots/apply-all.png" width="32%" alt="包含一個個別設定，套用至所有遊戲">
  <img src="../../assets/screenshots/confirm-all.png" width="32%" alt="移除個別設定前確認保留已儲存的預設">
</p>

</details>

- 在**遊戲庫**中，用十字鍵或左搖桿移動藍色選取框。短按 **A** 啟動遊戲，長按開啟選項。在相簿中按左右鍵切換相片，按 **A** 放大或縮小。
- **最後一支控制器中斷連線時**，遊戲會自動暫停。可以切換到觸控鍵盤繼續遊玩。

<p align="center">
  <img src="../../assets/screenshots/rg-dpad-cursor.png" width="32%" alt="格狀檢視中選取金色最愛卡匣的游標">
  <img src="../../assets/screenshots/rg-list-cursor.png" width="32%" alt="十字鍵選取的清單第二列">
  <img src="../../assets/screenshots/rg-photo-album.png" width="32%" alt="掌機相簿中的上一張與下一張按鈕">
</p>

透過 **Keypad settings → Touch test → Show keys** 可查看透明按鍵的位置。

<p align="center">
  <img src="../../assets/screenshots/hidden.png" width="48%" alt="方形螢幕上隱藏兩側按鍵後測試觸控">
  <img src="../../assets/screenshots/reveal.png" width="48%" alt="查看隱藏按鍵的位置">
</p>

設定 **Daijishō、ES-DE、Beacon、Pegasus** 等外部啟動器前，請先從 WIPI-X 遊戲庫啟動一次遊戲。各啟動器的實際啟動情形尚未逐一驗證。[掌機與控制器設定](../../docs/HANDHELDS.md#english)

## 支援平台與執行環境

| 平台 | 支援範圍 |
| --- | --- |
| Android 8.0 以上 | `arm64-v8a` · `armeabi-v7a` · `x86_64` |
| KTF WIPI | 原生 Clet 與 WIPI Java Jlet。自 0.1.122 起，新開始的遊戲會取得虛擬手機門號。 |
| LGT WIPI | 原生 Clet 與 WIPI Java Jlet。遊戲隨附的資源會以唯讀方式開啟，與存檔資料分開。 |
| SKT | SKVM 與 WIPI Java 執行環境 |
| J2ME MIDP 1.0 / 2.0 | 單獨的 `.jar` 或配對的 `.jad` + `.jar` |
| 3D 圖形 | JSR-184 M3G · Mascot Capsule v3 |
| 音訊 | SMAF (MMF) · WAV / ADPCM · SMF MIDI · Tone |

### 版本差異與限制

- 同名遊戲可能因**電信業者和遊戲版本**而有不同的執行結果。可用 SHA-256 辨識版本。OMA DRM、電信業者憑證與用戶身分驗證仍然有效。
- **後續支援計畫。** SKT WIPI 原生 Clet 延至 1.x 或 2.0，SKT GVM / GNEX 與 KTF BREW 預計在 2.0 支援。目前的版本無法執行這些平台的遊戲。
- **存檔。** 請使用遊戲本身的存檔功能，WIPI-X 1.0 尚未提供即時存檔。可匯出和還原 `.wipixsave`，或透過 SAF 自動備份到資料夾。使用虛擬門號的 KTF 備份須用 0.1.122 以上版本還原。

[各版本相容性](../../docs/COMPATIBILITY.md) · [遊戲目錄](https://wipix.valiostudio.com/en/games/) · [早期測試結果](../../docs/COMPATIBILITY.md#english)

## 各種裝置上的遊戲畫面

<table>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/play-wide.png" width="48%" alt="橫向遊戲，兩側按鍵不透明度 60%">
      <img src="../../assets/screenshots/wide-assign.png" width="48%" alt="橫向畫面中確認只為這款遊戲將 X 鍵對應到數字 5"><br>
      <b>手機橫向畫面 · 兩側按鍵與單款遊戲的按鍵對應</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/rg-library-recent.png" width="32%" alt="方形螢幕掌機上的最近遊玩紀錄和遊戲庫">
      <img src="../../assets/screenshots/rg-play-dotgrid.png" width="32%" alt="復古遊戲機上帶有點陣效果的海底場景">
      <img src="../../assets/screenshots/rg-pause-unified.png" width="32%" alt="掌機兩側按鍵之間的暫停選單"><br>
      <b>1:1 方形螢幕掌機 · 最近遊玩、像素格線與暫停選單</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/tb-library-recent.png" width="48%" alt="平板上的最近遊玩紀錄和遊戲庫">
      <img src="../../assets/screenshots/tb-pause-unified.png" width="48%" alt="平板上的暫停選單與兩側按鍵"><br>
      <b>平板電腦 · 遊戲庫與暫停選單</b>
    </td>
  </tr>
</table>

截圖中的原創遊戲僅供示範，未隨應用程式提供。

## 快速上手

1. 在 Android 8.0 以上的裝置上[從 Google Play 安裝 WIPI-X](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)。
2. 點選 **Add a file**，選取 `.zip`、`.jar`、配對的 `.jad` + `.jar`、`.wipix`、`.kdf`、`.lgt` 或 `.kwf`。
3. 開啟遊戲，設定鍵盤、LCD 濾鏡與控制器。若要使用傳統手機選單，請選擇 **Settings → App appearance → 2G feature phone**。
4. 在遊戲內存檔並離開。匯出 `.wipixsave`，或在 **Automatic save backup** 中透過 SAF 選擇備份資料夾。

[入門指南](../../docs/GETTING_STARTED.md#quick-start-in-english) · [相容性說明](../../docs/COMPATIBILITY.md) · [掌機與控制器設定](../../docs/HANDHELDS.md#english) · [RetroBook 攻略](https://retrobook.valiostudio.com/)

## 疑難排解與問題回報

- **首次啟動時提示重新啟動手機。** 如果接著遊戲就關閉了，請從遊戲庫再次開啟同一款遊戲。
- **遇到通訊錯誤。** 從暫停選單為這次執行開啟虛擬通訊，再試一次。如果遊戲不會重試，請在啟動前選擇 **Game details → Turn on Virtual network once**。登入、付款、上傳排名和下載仍需要原本的伺服器。
- **確認遊戲版本。** 在 **Game details** 或 2G 模式的 **Library options** 選擇 **Copy diagnostics with SHA-256**。發布前請先檢查複製的內容。

請附上裝置型號、Android 和 WIPI-X 版本、遊戲名稱、電信業者與遊戲版本、重現步驟、預期結果和實際結果。回報內容會公開顯示。請勿上傳個人資訊、遊戲原檔或存檔，截圖中請遮住遊戲名稱、圖示和遊玩畫面。

[回報問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [按鍵與裝置問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [提出遊戲支援需求或投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [其他協助](../../SUPPORT.md)

[更新紀錄](../../docs/UPDATES.md) · [測試版說明](../../docs/TESTING.md#english) · [關於 WIPI-X](https://wipix.valiostudio.com/en/about/) · [官方網站](https://wipix.valiostudio.com/) · [隱私權政策](https://wipix.valiostudio.com/privacy/) · [來信聯絡](mailto:wipix@valiostudio.com)
