# WIPI-X

[한국어](../../README.md) · [English](en.md) · **日本語** · [简体](zh-CN.md) · [繁體](zh-TW.md)

WIPI-X は韓国の KTF・LGT・SKT 向け携帯電話ゲームと Java ゲーム（J2ME MIDP）を Android で遊べるエミュレーターです。ゲームとセーブデータは端末に保存されます。

[**Google Play で入手**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [0.1.123 の変更点](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123)

<p align="center">
  <a href="../../assets/screenshots/v123-ds.png"><img src="../../assets/screenshots/v123-ds.png" width="49%" alt="DS Lite のゲーム一覧とファイル追加ボタン"></a>
  <a href="../../assets/screenshots/v123-night-flight.png"><img src="../../assets/screenshots/v123-night-flight.png" width="49%" alt="夜空の飛行機を動かす左右のキー"></a>
</p>

## ゲームを追加する

ゲームは同梱されていません。お持ちの `.zip`、`.jar`、`.wipix` を **Add a file** で選んでください。ゲームが 1 本だけ入った ZIP は解凍せずに開けます。

2 本目からは **Add** でフォルダーも選べます。ゲームをタップすると起動します。詳細を確認するときは、長押しして **Game details** を選びます。

[初めての方へ](../../docs/GETTING_STARTED.md#quick-start-in-english) · [互換性](../../docs/COMPATIBILITY.md#english) · [ゲームカタログ](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略情報](https://retrobook.valiostudio.com/)

## 携帯電話のメニューに切り替える

**Settings → App appearance → Turn on the 2G feature phone shell** で、端末のテーマと通信会社のゲーム一覧を選びます。別々の通信会社と端末の組み合わせも試せます。

<p align="center">
  <a href="../../assets/screenshots/v123-appearance.png"><img src="../../assets/screenshots/v123-appearance.png" width="32%" alt="携帯電話モードと明るさの設定"></a>
  <a href="../../assets/screenshots/v123-phone.png"><img src="../../assets/screenshots/v123-phone.png" width="32%" alt="Anyplay の待受画面とテンキー"></a>
  <a href="../../assets/screenshots/v123-keypad.png"><img src="../../assets/screenshots/v123-keypad.png" width="32%" alt="画面の十字キーで選べる 2G メニュー"></a>
</p>

数字キーの上にあるボタンでキーパッドを折りたためます。画面が正方形の携帯ゲーム機では、メニューを開くとキーパッドが自動で隠れます。

<details>
<summary>端末テーマ 6 種と通信会社別のゲーム一覧 3 種を見る</summary>

<p align="center">
  <a href="../../assets/screenshots/v123-menu.png"><img src="../../assets/screenshots/v123-menu.png" width="32%" alt="Anyplay Color のアイコンメニュー"></a>
  <a href="../../assets/screenshots/v123-anyplay-black.png"><img src="../../assets/screenshots/v123-anyplay-black.png" width="32%" alt="Anyplay Black GUI の土星の壁紙"></a>
  <a href="../../assets/screenshots/v123-wyon-chocolate.png"><img src="../../assets/screenshots/v123-wyon-chocolate.png" width="32%" alt="赤い選択枠の WYON Chocolate メニュー"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-wyon-lollipop.png"><img src="../../assets/screenshots/v123-wyon-lollipop.png" width="32%" alt="WYON Lollipop の待受画面"></a>
  <a href="../../assets/screenshots/v123-fly.png"><img src="../../assets/screenshots/v123-fly.png" width="32%" alt="FLY Sky のリストメニュー"></a>
  <a href="../../assets/screenshots/v123-fever.png"><img src="../../assets/screenshots/v123-fever.png" width="32%" alt="FEVER Classic の飛行機の壁紙"></a>
</p>

<p align="center">
  <a href="../../assets/screenshots/v123-entry.png"><img src="../../assets/screenshots/v123-entry.png" width="32%" alt="WATE wPlayon のゲーム一覧"></a>
  <a href="../../assets/screenshots/v123-magic.png"><img src="../../assets/screenshots/v123-magic.png" width="32%" alt="magic Multi-Box のゲーム一覧"></a>
  <a href="../../assets/screenshots/v123-ez-x.png"><img src="../../assets/screenshots/v123-ez-x.png" width="32%" alt="ez-X OX のゲーム一覧"></a>
</p>

</details>

## 画面のキー配置とボタン割り当て

**Settings → Screen & keypad → Move & resize** でキーの位置や大きさを調整します。縦画面と横画面の配置は個別に保存されます。不透明度を 0% にしてもタッチ操作は有効です。

ゲームパッドやキーボードの割り当ては **Settings → Key mapping** で変更できます。**Test keys** を開いて十字キーの右を押すと、ゲーム側にどのキーが届くか確認できます。

<p align="center">
  <a href="../../assets/screenshots/v123-move.png"><img src="../../assets/screenshots/v123-move.png" width="32%" alt="数字の 5 を選んだキー配置画面"></a>
  <a href="../../assets/screenshots/v123-keymap.png"><img src="../../assets/screenshots/v123-keymap.png" width="32%" alt="コントローラーの共通プリセット"></a>
  <a href="../../assets/screenshots/v123-test.png"><img src="../../assets/screenshots/v123-test.png" width="32%" alt="十字キーの右を押したときのテスト結果"></a>
</p>

[携帯ゲーム機とコントローラーの設定](../../docs/HANDHELDS.md#english)

## 機種変更の前に

ゲーム内でセーブして終了し、ゲーム一覧で対象のゲームを長押しして `.wipixsave` を書き出します。元のゲームファイルと一緒に新しい端末に移してください。設定から自動バックアップ先も選べます。

仮想電話番号を使用する KTF ゲームの新しいバックアップは 0.1.122 以降で復元してください。更新はアプリを削除せず、Google Play で行ってください。

## ゲームが始まらないとき

初回起動時に携帯電話の再起動を求められてゲームが閉じたら、一覧から同じゲームをもう一度開いてください。

**Simulate a network connection** がオンの状態で接続画面から進まない場合は、ゲームを終了します。一覧で長押しして **Start once without simulation** をお試しください。サービスを終了したサーバーでの認証、購入、ダウンロードが必要な場面では進めないことがあります。

## 不具合の報告

端末名、Android と WIPI-X のバージョン、ゲームの版、直前の操作をお知らせください。報告は公開されます。個人情報やゲーム本体、セーブデータは投稿せず、画像ではゲーム名、アイコン、プレイ画面を隠してください。

[不具合報告](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [コントローラーの問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [ゲームの要望・投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [サポート](../../SUPPORT.md)

<details>
<summary>対応端末</summary>

Android 8.0 以降のスマートフォン、タブレット、携帯ゲーム機で利用できます。

`arm64-v8a` · `armeabi-v7a` · `x86_64`

</details>

[更新履歴](../../docs/UPDATES.md) · [テスト版をお使いの方へ](../../docs/TESTING.md#english) · [WIPI-X について](https://wipix.valiostudio.com/en/about/)

[公式サイト](https://wipix.valiostudio.com/) · [プライバシー](https://wipix.valiostudio.com/privacy/) · [メールで問い合わせる](mailto:wipix@valiostudio.com)
