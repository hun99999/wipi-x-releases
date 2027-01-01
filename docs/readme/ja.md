# WIPI-X

[한국어](../../README.md) · [English](en.md) · **日本語** · [简体中文](zh-CN.md) · [繁體中文](zh-TW.md)

### 韓国の携帯電話ゲームを Android で遊べるエミュレーター

WIPI-X は、韓国の KTF・LGT・SKT 向けの WIPI・SKVM ゲームと Java ゲーム（J2ME MIDP）に対応しています。利用権のあるゲームファイルを追加すれば、タッチキーパッドやコントローラーでオフラインプレイを楽しめます。アプリにゲームは付属しません。

[**Google Play で入手**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [1.0.4 (128) リリースノート](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.4) · [公式サイト](https://wipix.valiostudio.com/) · [互換性](../../docs/COMPATIBILITY.md) · [ゲームカタログ](https://wipix.valiostudio.com/en/games/)

| 正式版と動作環境 | 対応形式 | 画面 |
| :---: | :---: | :---: |
| **1.0.4 (128)** · Android 8.0+<br>arm64-v8a · armeabi-v7a · x86_64 | WIPI Clet · Jlet<br>SKVM · J2ME | DS Lite · DSi<br>2G 携帯電話 |

<p align="center">
  <img src="../../assets/screenshots/library-recent.png" width="32%" alt="直前に遊んだゲームと 4 本のカートリッジ">
  <img src="../../assets/screenshots/playing.png" width="32%" alt="ピンクのキーパッドで森の小道の手紙を集める場面">
  <img src="../../assets/screenshots/sky.png" width="32%" alt="FLY Sky のイルカの壁紙、角の丸いひし形の十字キーと中央の丸い OK キー">
</p>

## ダウンロードと更新

| 配布元 | バージョン | Android と対応 ABI | 入手先 |
| --- | --- | --- | --- |
| Google Play | 1.0.4 (128) | Android 8.0 以上 · `arm64-v8a` · `armeabi-v7a` · `x86_64` | [インストール・更新](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) |

スマートフォン、タブレット、Android 搭載の携帯ゲーム機に Google Play からインストールできます。セーブデータを引き継ぐには、アプリを削除せずにそのまま更新してください。

[更新履歴](../../docs/UPDATES.md) · [テスト版をお使いの方へ](../../docs/TESTING.md#english) · [初めての方へ](../../docs/GETTING_STARTED.md#quick-start-in-english)

## ライブラリとデータの管理

**Add a file** でファイルを選ぶか、**Add games** からフォルダごと取り込みます。ファイルの中身から実行形式を自動判別するので、ランタイムを選ぶ必要はありません。

| ゲームファイル | 取り込み方 |
| --- | --- |
| `.zip` · `.jar` · `.wipix` | ゲームが 1 本だけ入った ZIP は解凍せずに選びます。JAR 単体でも開けます。 |
| `.jad` + `.jar` | 同じストレージの同じフォルダから、対になる 2 ファイルを一緒に選びます。 |
| `.kdf` · `.lgt` · `.kwf` | ファイルを直接選びます。拡張子が変わっていても中身を確認します。 |

再圧縮したゲームやリソースを変更したゲーム、二重に ZIP で包んだファイル、CP949 の韓国語フォルダ名や `%XX` JAD パス、ZIP64/v45 ヘッダーを認識します。以前に取り込んだ KTF・LGT のゲームで形式を判別できなかったものも自動で再確認します。取り込みに失敗した場合は、暗号化、ファイルの破損、複数のゲームが入った ZIP、一括取り込みの容量超過などの原因が表示されます。

- **Last played** には、最後に遊んだ場面がサムネイルで表示されます。グリッドとリストを切り替え、タイトルで検索したり **KTF · LGT · SKT · J2ME · WIPI** で絞り込んだりできます。タップで起動し、長押しでお気に入りへの追加や **Game details** の表示ができます。
- **プレイ日記**は **Play time** の日付をタップすると開きます。**Daily play diary** のカレンダーで日を選ぶと、ゲーム別のプレイ時間がわかります。ライブラリにあるゲームは記録から詳細に戻れます。
- **フォトアルバム**は **Game details → My screenshots** から開きます。矢印で写真を送り、タップして拡大・縮小します。無劣化の PNG 画像は Android 10 以降では `Pictures/WIPI-X/`、それ以前はアプリ専用の Pictures フォルダに保存されます。
- **手動バックアップ**は **Game details → Save backup** から `.wipixsave` に書き出し、同じ版のゲームに復元します。端末を替えるときは元のゲームファイルも一緒に移してください。
- **自動バックアップ**は **Settings → Automatic save backup** で Android のフォルダ選択画面（SAF）を開き、端末か SD カードの保存先を指定します。正常に終了すると変更のあったセーブデータをバックアップします。
- **ゲームの版の確認**には **Game details → Copy diagnostics with SHA-256** をタップします。ゲームファイルを送らずに版を特定できます。

<p align="center">
  <img src="../../assets/screenshots/game-detail.png" width="32%" alt="バックアップ、アルバム、プレイ時間を開けるゲーム詳細">
  <img src="../../assets/screenshots/photo-album.png" width="32%" alt="アルバムで開いた夕焼けの空を飛ぶ場面">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="クイック操作・キーパッド・その他の3タブ一時停止メニューと上部の再開ボタン">
</p>

タブレットでは左に最後に遊んだゲーム、右にゲーム一覧が表示されます。一時停止メニューは左右のキーの間に開きます。

<p align="center">
  <img src="../../assets/screenshots/tb-library-recent.png" width="48%" alt="タブレットのプレイ履歴とゲーム一覧">
  <img src="../../assets/screenshots/tb-pause-unified.png" width="48%" alt="タブレットの一時停止メニューと左右のキー">
</p>

## 2G 携帯電話モード

**Settings → App appearance → 2G feature phone** を選びます。同じメニューからいつでも DS Lite・DSi の画面に戻せます。

| 機能 | 使い方 |
| --- | --- |
| テーマ 6 種 | FLY Sky · WYON Lollipop · Anyplay Black GUI<br>Anyplay Color · WYON Chocolate · FEVER Classic<br>**Phone theme** を選び、**Keypad skin** を **Auto** にするとキーの外観も変わります。 |
| ポータル 3 種 | **Library theme** でキャリア別のポータル WATE (wPlayon)・magic (w)・ez-X (OX) を選びます。<br>携帯電話のテーマとは別に設定でき、どのポータルからも同じゲーム一覧を開けます。 |
| キー操作 | 起動画面からポータルを経てゲームを開くまで、キーだけで操作できます。<br>待受画面では ↑ でメニュー、← で受信箱、→ でゲーム一覧、↓ でプレイ時間を開きます。<br>一覧では `1–9` で表示中の番号に対応するゲームを起動できます。 |
| 折りたたみ | キーパッドをたたむと表示できる行数が増えます。<br>画面が 1:1 の携帯ゲーム機ではメニューを開くと自動で隠れます。 |
| 待受メモ | **Standby note** に一言メモを入れたり、指定日までのカウントダウン（D-Day）を表示したりできます。 |
| 受信箱 | **Inbox** で最新の更新案内をリアルタイムに確認し、複数行の本文をオフラインでも読めます。 |
| ステータスバー | ゲーム中の 2G ステータスバーには KTF の電波と電池残量が同期して表示されます。<br>ベゼルに自動配置、ゲーム画面の上端 20 px に重ねて表示、非表示から選べます。 |

**Find game → Consonant Dial Find** では韓国語の天地人（Cheonjiin）キーパッドでタイトルを検索できます。「달빛」なら各音節の最初の子音 ㄷ と ㅂ に対応する `67`、英字の GAME なら `4263` を入力します。**Results → Library options** からゲームの起動やアルバムの表示ができます。

<p align="center">
  <img src="../../assets/screenshots/2g-wate-gamebox.png" width="32%" alt="WATE のゲーム一覧と絞り込み">
  <img src="../../assets/screenshots/2g-dial-find.png" width="32%" alt="天地人の数字検索で 67 に一致する候補">
  <img src="../../assets/screenshots/2g-options-album.png" width="32%" alt="ライブラリのアルバムと SHA-256 付き診断のコピー">
</p>

<p align="center">
  <img src="../../assets/screenshots/2g-menu.png" width="32%" alt="2G 携帯電話の 3x3 メニューで WIPI ゲーム一覧を選択した画面">
  <img src="../../assets/screenshots/2g-inbox-list.png" width="32%" alt="更新案内が並んだ 2G 受信箱の一覧">
  <img src="../../assets/screenshots/2g-inbox-multiline.png" width="32%" alt="2G 受信箱で複数行の本文として更新内容を読む画面">
</p>

### 携帯電話のテーマ

<p align="center">
  <img src="../../assets/screenshots/sky.png" width="32%" alt="FLY Sky のイルカの壁紙、角の丸いひし形の十字キーと中央の丸い OK キー">
  <img src="../../assets/screenshots/lollipop.png" width="32%" alt="WYON Lollipop の桜とパール色のキー">
  <img src="../../assets/screenshots/black-gui.png" width="32%" alt="Anyplay Black GUI の環のある惑星と角形の方向キー">
</p>

<p align="center">
  <img src="../../assets/screenshots/color.png" width="32%" alt="Anyplay Color の海辺の風車">
  <img src="../../assets/screenshots/chocolate.png" width="32%" alt="WYON Chocolate の夜景と赤い方向キー">
  <img src="../../assets/screenshots/classic.png" width="32%" alt="FEVER Classic の夕日と複葉機">
</p>

## 操作と画面表示の設定

### 全画面表示と Display filter (LCD shader)

- **全画面表示**では縦横どちらでもステータスバーとナビゲーションバーが自動で隠れます。Android 15～17 ではカメラの切り欠きに合わせてベゼルを調整します。
- **Settings → Screen & keypad → Display filter (LCD shader)** または一時停止メニューの **Display filter** から 8 種類のシェーダーを選択・切替できます。上段左から **Sharp pixels**、**Pixel grid**、**Classic STN**、中段左から **TFT RGB subpixel (LCD3x)**、**Scanlines**、**Mono dot matrix (DMG)** で、選択画面では **Smooth** と **Retro backlit LCD** もプレビューできます。

<p align="center">
  <img src="../../assets/screenshots/filter-sharp.png" width="32%" alt="Sharp pixels で表示した森の小道">
  <img src="../../assets/screenshots/filter-dotgrid.png" width="32%" alt="Pixel grid で表示した森の小道">
  <img src="../../assets/screenshots/filter-stn.png" width="32%" alt="Classic STN で表示した森の小道">
</p>

<p align="center">
  <img src="../../assets/screenshots/filter-tftrgb.png" width="32%" alt="TFT RGB subpixel (LCD3x) で表示した森の小道">
  <img src="../../assets/screenshots/filter-scanlines.png" width="32%" alt="Scanlines を適用した森の小道">
  <img src="../../assets/screenshots/filter-dmg.png" width="32%" alt="Mono dot matrix (DMG) を適用した森の小道">
</p>

<p align="center">
  <img src="../../assets/screenshots/lcd-filter-picker.png" width="32%" alt="8 種類の Display filter (LCD shader) プレビューと選択一覧">
  <img src="../../assets/screenshots/filter-backlit.png" width="32%" alt="Retro backlit LCD を適用した森の小道">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="倍速・ゲーム音ミュート・画面倍率・画面フィルターをまとめた3タブ一時停止メニュー">
</p>

### 一時停止、ゲーム速度とタッチキーパッド

- **一時停止メニュー**は **Quick · Keypad · More** の 3 タブに分かれ、上部の **Resume** からいつでも戻れます。**Quick** で **Speed · 1×**、音楽アプリと同時再生できる **Game sound** ミュート、画面倍率（Fit・Fill Vertical・Integer）、**Display filter** をすばやく切り替え、**More** から **Screenshot** と **Photo album** を開けます。
- **縦画面**の配置は Classic・Split・Large・Digits・Overlay の 5 種類です。**Settings → Screen & keypad → Move & resize** でキーの位置や大きさを変えると、縦横別々に保存されます。
- **横画面**では **Keypad** タブや **Settings → Screen & keypad** から左右キーパッドの大きさを `50%–130%` で細かく調整でき、**Fill Vertical** で上下の余白なく画面を表示できます。振動の強さや不透明度も調整でき、不透明度 `0%` でも元の位置をタップすれば入力できます。

### 韓国語入力と仮想通信

- **韓国語の入力時**には、KTF・LGT・SKT・WIPI Java・J2ME のゲームでシステムキーボード（IME）と天地人キーパッドを切り替えられます。
- **Virtual network → Turn on once** を一時停止メニューで選ぶと、次の接続確認から今回の起動中だけ端末内で応答します。一度でも有効にすると終了時のフォルダへの自動バックアップは省略されます。ゲーム内のセーブと手動バックアップは引き続き使えます。

### コントローラーと携帯ゲーム機

**Settings → Key mapping** で共通設定の **All games** またはゲーム別の **Choose game** を選びます。**All keys** では非表示のキーや一時停止も含め、各キーに割り当てたコントローラーのボタンやキーボードのキーをリアルタイムで確認できます。

<p align="center">
  <img src="../../assets/screenshots/pause-unified.png" width="32%" alt="クイック操作・キーパッド・その他の3タブ一時停止メニューと上部の再開ボタン">
  <img src="../../assets/screenshots/virtual-network.png" width="32%" alt="今回の起動時だけ仮想通信を有効にする確認画面">
  <img src="../../assets/screenshots/all-keys-guide.png" width="32%" alt="全キー一覧で決定を選択し、A ボタン、十字キーの中央、Enter キーの割り当てを確認">
</p>

数字の **5** を選び、**Assign** を押してからコントローラーの **X** を押して離します。保存後に **Test keys** で **X** をもう一度押すと **X → 5** と表示されます。

<p align="center">
  <img src="../../assets/screenshots/map-five.png" width="32%" alt="携帯電話の数字キー 5 を選択">
  <img src="../../assets/screenshots/assign-x.png" width="32%" alt="X の割り当てを左メニューから数字 5 に変更する前の確認">
  <img src="../../assets/screenshots/test-x.png" width="32%" alt="キーのテストでゲームパッドの X が数字の 5 として認識されたところ">
</p>

<details>
<summary>プリセットの再利用と共通設定への戻し方</summary>

**New preset** で現在の割り当てをコピーし、別のゲームでも使えます。**Reset → Follow global settings** を選ぶと、以降は共通設定の変更が反映されます。

<p align="center">
  <img src="../../assets/screenshots/choose-game.png" width="32%" alt="個別設定と共通設定を使うゲームの一覧">
  <img src="../../assets/screenshots/presets.png" width="32%" alt="共通設定と標準プリセットの一覧">
  <img src="../../assets/screenshots/reset.png" width="32%" alt="共通設定、作成時のキー、標準のいずれかを選択">
</p>

**Apply globally** ではゲーム別の指定が残ります。個別指定も解除するには該当欄にチェックを入れ、**Apply to all games** で対象の件数を確認します。保存したプリセットは残ります。

<p align="center">
  <img src="../../assets/screenshots/common.png" width="32%" alt="ゲームごとの指定を残して共通プリセットを適用">
  <img src="../../assets/screenshots/apply-all.png" width="32%" alt="個別設定 1 件も含めてすべてのゲームに適用">
  <img src="../../assets/screenshots/confirm-all.png" width="32%" alt="個別設定の解除前に保存済みのプリセットを残すことを確認">
</p>

</details>

- **ライブラリ**では十字キーか左スティックで青い枠を動かし、**A** を短く押して起動、長押しでオプションを開きます。アルバムでは左右で写真を切り替え、**A** で拡大・縮小します。
- **最後のコントローラーが切断されると**ゲームが一時停止します。タッチキーパッドに切り替えて続けられます。

<p align="center">
  <img src="../../assets/screenshots/rg-dpad-cursor.png" width="32%" alt="グリッドでお気に入りの金色のカートリッジを囲むカーソル">
  <img src="../../assets/screenshots/rg-list-cursor.png" width="32%" alt="十字キーで選択したリストの 2 行目">
  <img src="../../assets/screenshots/rg-photo-album.png" width="32%" alt="携帯ゲーム機のアルバムで前後の写真に移るボタン">
</p>

透明にしたキーの位置は **Keypad settings → Touch test → Show keys** で確認できます。

<p align="center">
  <img src="../../assets/screenshots/hidden.png" width="48%" alt="正方形の画面で左右のキーを非表示にしてテスト">
  <img src="../../assets/screenshots/reveal.png" width="48%" alt="非表示のキーの位置を確認">
</p>

**Daijishō・ES-DE・Beacon・Pegasus** などの外部ランチャーを設定する前に、WIPI-X のライブラリからゲームを一度起動してください。各ランチャーからの起動は未検証です。[携帯ゲーム機とコントローラーの設定](../../docs/HANDHELDS.md#english)

## 対応プラットフォームとランタイム

| プラットフォーム | 対応範囲 |
| --- | --- |
| Android 8.0 以上 | `arm64-v8a` · `armeabi-v7a` · `x86_64` |
| KTF WIPI | ネイティブ Clet と WIPI Java Jlet。0.1.122 以降、新しく始めるゲームには仮想電話番号を渡します。 |
| LGT WIPI | ネイティブ Clet と WIPI Java Jlet。付属のリソースは読み取り専用で開き、セーブデータと分けて扱います。 |
| SKT | SKVM と WIPI Java の実行環境 |
| J2ME MIDP 1.0 / 2.0 | `.jar` 単体、または対になる `.jad` + `.jar` |
| 3D グラフィックス | JSR-184 M3G · Mascot Capsule v3 |
| オーディオ | SMAF (MMF) · WAV / ADPCM · SMF MIDI · Tone |

### 対応範囲と制限事項

- 同じタイトルでも**キャリアやゲームの版**によって動作が異なることがあります。SHA-256 で版を識別できます。OMA DRM、キャリア証明書、加入者認証のチェックは引き続き適用されます。
- **今後の対応予定**は SKT WIPI ネイティブ Clet が 1.x または 2.0、SKT GVM / GNEX と KTF BREW が 2.0 です。現行版では実行できません。
- **セーブ**にはゲーム内の機能を使います。WIPI-X 1.0 にクイックセーブはありません。`.wipixsave` の書き出し・復元や SAF フォルダへの自動バックアップが使えます。仮想電話番号を使う KTF のバックアップは 0.1.122 以降で復元してください。

[版ごとの互換性](../../docs/COMPATIBILITY.md) · [ゲームカタログ](https://wipix.valiostudio.com/en/games/) · [初期のテスト結果](../../docs/COMPATIBILITY.md#english)

## 端末別のプレイ画面

<table>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/play-wide.png" width="48%" alt="横画面で左右のキーの不透明度を 60% に設定">
      <img src="../../assets/screenshots/wide-assign.png" width="48%" alt="横画面でこのゲームだけ X を数字の 5 に割り当てる確認画面"><br>
      <b>スマートフォンの横画面 · 左右のキーとゲーム別の割り当て</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/rg-library-recent.png" width="32%" alt="正方形の画面に並ぶ直前のゲームとライブラリ">
      <img src="../../assets/screenshots/rg-play-dotgrid.png" width="32%" alt="レトロゲーム機でドットグリッドを重ねた海中の場面">
      <img src="../../assets/screenshots/rg-pause-unified.png" width="32%" alt="携帯ゲーム機の左右のキーの間に開いた一時停止メニュー"><br>
      <b>1:1 の携帯ゲーム機 · プレイ履歴、Pixel grid、一時停止</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../../assets/screenshots/tb-library-recent.png" width="48%" alt="タブレットのプレイ履歴とゲーム一覧">
      <img src="../../assets/screenshots/tb-pause-unified.png" width="48%" alt="タブレットの一時停止メニューと左右のキー"><br>
      <b>タブレット · ライブラリと一時停止</b>
    </td>
  </tr>
</table>

画面のゲームはデモ用に制作したオリジナル作品で、アプリには付属しません。

## 初めての方へ

1. Android 8.0 以上の端末に [Google Play から WIPI-X をインストール](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)します。
2. **Add a file** で `.zip`、`.jar`、`.jad` + `.jar` のペア、`.wipix`、`.kdf`、`.lgt`、`.kwf` のいずれかを選びます。
3. ゲームを開き、キーパッド、LCD フィルター、コントローラーを設定します。携帯電話のメニューを使うには **Settings → App appearance → 2G feature phone** を選びます。
4. ゲーム内でセーブして終了します。`.wipixsave` を書き出すか、**Automatic save backup** で SAF の保存先フォルダを指定します。

[スタートガイド](../../docs/GETTING_STARTED.md#quick-start-in-english) · [互換性](../../docs/COMPATIBILITY.md) · [携帯ゲーム機とコントローラー](../../docs/HANDHELDS.md#english) · [RetroBook 攻略情報](https://retrobook.valiostudio.com/)

## トラブルシューティングと報告

- **初回起動時に携帯電話の再起動を求められた場合**は、ゲームが閉じたあとにライブラリから同じゲームをもう一度開いてください。
- **通信エラーで進めない場合**は、一時停止メニューで今回だけ仮想通信を有効にして再試行します。再試行できないゲームは起動前に **Game details → Turn on Virtual network once** を選びます。ログイン、決済、ランキング登録、ダウンロードには元のサーバーが必要です。
- **ゲームの版を伝えるには**、**Game details** または 2G の **Library options** で **Copy diagnostics with SHA-256** を選び、投稿前にコピーした内容を確認してください。

端末名、Android と WIPI-X のバージョン、ゲーム名、キャリアと版、再現手順、期待した動作と実際の結果をお知らせください。報告は公開されます。個人情報、ゲーム本体やセーブデータは投稿せず、画像ではゲーム名、アイコン、プレイ画面を隠してください。

[不具合報告](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [ボタン・機器の問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [ゲームの要望・投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [サポート](../../SUPPORT.md)

[更新履歴](../../docs/UPDATES.md) · [テスト版をお使いの方へ](../../docs/TESTING.md#english) · [WIPI-X について](https://wipix.valiostudio.com/en/about/) · [公式サイト](https://wipix.valiostudio.com/) · [プライバシーポリシー](https://wipix.valiostudio.com/privacy/) · [メールで問い合わせる](mailto:wipix@valiostudio.com)
