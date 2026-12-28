# WIPI-X

[한국어](../../README.md) · [English](en.md) · **日本語** · [简体](zh-CN.md) · [繁體](zh-TW.md)

WIPI-X は韓国の KTF・LGT・SKT 向け携帯電話ゲームと Java ゲーム（J2ME MIDP）を Android で遊べるエミュレーターです。ゲームとセーブデータは端末に保存されます。

[**Google Play で入手**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [1.0.0 (124) 変更点](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.0)

<p align="center">
  <a href="../../assets/screenshots/v123-forest.png"><img src="../../assets/screenshots/v123-forest.png" width="32%" alt="縦画面の標準キーで森の手紙を集める場面"></a>
  <a href="../../assets/screenshots/v123-stars.png"><img src="../../assets/screenshots/v123-stars.png" width="32%" alt="左右に分けたキーで夜空の星を集める場面"></a>
  <a href="../../assets/screenshots/v123-reef-phone.png"><img src="../../assets/screenshots/v123-reef-phone.png" width="32%" alt="縦画面で潜水艇を操作して宝石を2つ集めた場面"></a>
</p>

画面の3作品は撮影用に制作したサンプルです。アプリにゲームは付属しません。

## ゲームを追加する

**Add a file** でお持ちの `.zip`、`.jar`、`.wipix` を選びます。ゲームが 1 本だけ入った ZIP は解凍不要です。`.jad` と `.jar` が対になっている場合は、同じフォルダから両方を選んでください。

**Add games** からフォルダごと取り込めます。ゲームをタップすると起動し、長押しすると **Game details** を開けます。

[初めての方へ](../../docs/GETTING_STARTED.md#quick-start-in-english) · [互換性](../../docs/COMPATIBILITY.md#english) · [ゲームカタログ](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略情報](https://retrobook.valiostudio.com/)

<p align="center">
  <a href="../../assets/screenshots/v123-library-titles.png"><img src="../../assets/screenshots/v123-library-titles.png" width="49%" alt="ゲーム3本とお気に入り2件が並ぶライブラリ"></a>
  <a href="../../assets/screenshots/v123-reef.png"><img src="../../assets/screenshots/v123-reef.png" width="49%" alt="正方形の画面で潜水艇を操って宝石を集める様子"></a>
</p>

## 1.0.0 の全画面表示とアルバム

縦向きでも横向きでも、全画面表示ではステータスバーとナビゲーションバーが自動で隠れます。一時停止メニューの **Screenshot** で、キーパッドを除いたゲーム画面だけを PNG で保存できます。

**Game details → My screenshots** で画像をタップすると、拡大・縮小できます。**Play time** で日付を選ぶと、その日のゲーム別プレイ時間がわかります。**Key mapping → All keys** では各キーに割り当てたボタンを確認できます。

<p align="center">
  <a href="../../assets/screenshots/game-detail.png"><img src="../../assets/screenshots/game-detail.png" width="32%" alt="バックアップ、アルバム、プレイ時間を開けるゲーム詳細"></a>
  <a href="../../assets/screenshots/photo-album.png"><img src="../../assets/screenshots/photo-album.png" width="32%" alt="アルバムで開いた夕焼けの空を飛ぶ場面"></a>
  <a href="../../assets/screenshots/all-keys-guide.png"><img src="../../assets/screenshots/all-keys-guide.png" width="32%" alt="全キー一覧で決定を選択し、A ボタン、十字キーの中央、Enter キーの割り当てを確認"></a>
</p>

## キー配置とボタン割り当て

**Settings → Screen & keypad → Move & resize** でキーの位置や大きさを調整します。縦画面と横画面の配置は個別に保存されます。 **Overlay** ではキーの不透明度を変更できます。0% にしても元の位置をタップすれば入力できます。

横向きで遊ぶには **Keypad settings** の詳細設定で、ゲームの画面の向きを **Landscape** にします。

<p align="center">
  <a href="../../assets/screenshots/v123-reef-wide.png"><img src="../../assets/screenshots/v123-reef-wide.png" width="100%" alt="横画面でゲームの左右に並ぶ方向キーと数字キー"></a>
</p>

ゲームパッドやキーボードの割り当ては **Settings → Key mapping** で変更できます。**Test keys** を開いて十字キーの右を押すと、ゲーム側にどのキーが届くか確認できます。

<details>
<summary>コントローラーの入力を確認する</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-keymap.png"><img src="../../assets/screenshots/v123-keymap.png" width="49%" alt="全ゲーム共通のコントローラー設定"></a>
  <a href="../../assets/screenshots/v123-test.png"><img src="../../assets/screenshots/v123-test.png" width="49%" alt="キーテストで右入力を確認"></a>
</p>

</details>

携帯ゲーム機では、十字キーか左スティックでゲーム一覧の青い枠を動かします。**A** を短く押すとゲームが起動し、長押しするとオプションが開きます。アルバムでは左右で画像を切り替え、**A** で拡大・縮小できます。

<p align="center">
  <a href="../../assets/screenshots/rg-dpad-cursor.png"><img src="../../assets/screenshots/rg-dpad-cursor.png" width="32%" alt="グリッドでお気に入りの金色のカートリッジを囲むカーソル"></a>
  <a href="../../assets/screenshots/rg-list-cursor.png"><img src="../../assets/screenshots/rg-list-cursor.png" width="32%" alt="十字キーで選択したリストの 2 行目"></a>
  <a href="../../assets/screenshots/rg-photo-album.png"><img src="../../assets/screenshots/rg-photo-album.png" width="32%" alt="携帯ゲーム機のアルバムで前後の写真に移るボタン"></a>
</p>

Daijishō、ES-DE、Beacon、Pegasus などの外部ランチャーを設定する前に、WIPI-X のゲーム一覧から目的のゲームを一度起動してください。

[携帯ゲーム機とコントローラーの設定](../../docs/HANDHELDS.md#english)

## 2G メニューに切り替える

**Settings → App appearance → 2G feature phone** を選ぶと、キーパッドだけでゲームを探して起動できます。**Phone theme** と **Library theme** は別々に選べます。

**Find game → Consonant Dial Find** で「달빛」の最初の子音 ㄷ と ㅂ に対応する `67`、英字の GAME なら `4263` を入力します。**Results → Library options** からゲームの起動やアルバムの表示ができます。受信箱を更新すると、届いた更新情報をオフラインでも読めます。

<p align="center">
  <a href="../../assets/screenshots/2g-dial-find.png"><img src="../../assets/screenshots/2g-dial-find.png" width="49%" alt="天地人の数字検索で 67 に一致する候補"></a>
  <a href="../../assets/screenshots/2g-options-album.png"><img src="../../assets/screenshots/2g-options-album.png" width="49%" alt="ライブラリのアルバムと SHA-256 付き診断のコピー"></a>
</p>

数字キーの上にあるボタンでキーパッドを折りたためます。画面が正方形の携帯ゲーム機では、メニューを開くとキーパッドが自動で隠れます。

<details>
<summary>全6種類のテーマと通信会社別のゲーム一覧を見る</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-hill.png"><img src="../../assets/screenshots/v123-hill.png" width="32%" alt="Anyplay カラーの風車"></a>
  <a href="../../assets/screenshots/v123-anyplay-black.png"><img src="../../assets/screenshots/v123-anyplay-black.png" width="32%" alt="Anyplay ブラックGUIの土星"></a>
  <a href="../../assets/screenshots/v123-chocolate-night.png"><img src="../../assets/screenshots/v123-chocolate-night.png" width="32%" alt="WYON チョコレートの夜景"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-lollipop-hills.png"><img src="../../assets/screenshots/v123-lollipop-hills.png" width="32%" alt="WYON ロリポップのうさぎと虹"></a>
  <a href="../../assets/screenshots/v123-dolphin.png"><img src="../../assets/screenshots/v123-dolphin.png" width="32%" alt="FLY スカイのイルカ"></a>
  <a href="../../assets/screenshots/v123-fever-blue.png"><img src="../../assets/screenshots/v123-fever-blue.png" width="32%" alt="FEVER クラシックの飛行機"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-wate-games.png"><img src="../../assets/screenshots/v123-wate-games.png" width="32%" alt="WATEで海のゲームを選択"></a>
  <a href="../../assets/screenshots/v123-magic-games.png"><img src="../../assets/screenshots/v123-magic-games.png" width="32%" alt="magicの一覧に表示したお気に入り2件"></a>
  <a href="../../assets/screenshots/v123-ez-games.png"><img src="../../assets/screenshots/v123-ez-games.png" width="32%" alt="ez-Xに並ぶJ2MEゲーム3本"></a>
</p>

</details>

## 機種変更の前に

ゲーム内でセーブして終了し、**Game details → Save backup** で `.wipixsave` を書き出します。元のゲームファイルと一緒に移し、同じ版で復元してください。**Settings → Automatic save backup** で自動バックアップ先も選べます。

仮想電話番号を使用する KTF ゲームの新しいバックアップは 0.1.122 以降で復元してください。更新はアプリを削除せず、Google Play で行ってください。

## ゲームが始まらないとき

初回起動時に携帯電話の再起動を求められてゲームが閉じたら、一覧から同じゲームをもう一度開いてください。

通信エラーで先に進めないときは、一時停止メニューで **Virtual network → Turn on once** を選びます。再試行できない場合は、起動前に **Game details** で有効にします。ログイン、決済、ダウンロードには実際のサーバーが必要です。仮想通信を使った回はフォルダへの自動バックアップが行われないため、ゲーム内でセーブしてください。

## 不具合の報告

ゲームの版を特定するには **Game details → Copy diagnostics with SHA-256** を使います。

端末名、Android と WIPI-X のバージョン、ゲームの版、直前の操作をお知らせください。報告は公開されます。個人情報やゲーム本体、セーブデータは投稿せず、画像ではゲーム名、アイコン、プレイ画面を隠してください。

[不具合報告](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [コントローラーの問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [ゲームの要望・投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [サポート](../../SUPPORT.md)

<details>
<summary>対応端末</summary>

Android 8.0 以降のスマートフォン、タブレット、携帯ゲーム機で利用できます。

`arm64-v8a` · `armeabi-v7a` · `x86_64`

</details>

[更新履歴](../../docs/UPDATES.md) · [テスト版をお使いの方へ](../../docs/TESTING.md#english) · [WIPI-X について](https://wipix.valiostudio.com/en/about/)

[公式サイト](https://wipix.valiostudio.com/) · [プライバシー](https://wipix.valiostudio.com/privacy/) · [メールで問い合わせる](mailto:wipix@valiostudio.com)
