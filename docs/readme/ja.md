<p align="center">
  <img src="../../assets/wipi-x.png" alt="WIPI-X" width="96" height="96">
</p>

# WIPI-X

[한국어](../../README.md) · [English](en.md) · **日本語** · [简体中文](zh-CN.md) · [繁體中文](zh-TW.md)

**あの頃の携帯ゲームを、今の Android で。**

WIPI-X は Valio Studio が独自に開発したエミュレーターです。韓国の KTF・LGT・SKT 向け携帯ゲームと Java ゲーム（J2ME MIDP）を Android スマートフォン、タブレット、携帯型ゲーム機で遊べます。ゲームとセーブデータは端末内で処理します。アカウント登録は不要で、広告もありません。ゲームファイルはご自身でご用意ください。

[Google Play でインストール・更新](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [正式版 0.1.123](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123) · [更新履歴](../../docs/UPDATES.md) · [互換性](../../docs/COMPATIBILITY.md#english)

| 標準のホーム | 2G 携帯電話メニュー | 通信事業者風のゲーム一覧 |
|:---:|:---:|:---:|
| ![標準のホーム](../../assets/screenshots/v123-ds.png) | ![2G 携帯電話メニュー](../../assets/screenshots/v123-menu.png) | ![通信事業者風のゲーム一覧](../../assets/screenshots/v123-entry.png) |

_正方形画面での韓国語版 0.1.123 の表示例です。操作説明には英語表示のボタン名を使っています。_

## 最初のゲームを開く

1. Android 8.0 以降の端末に、利用する権利のある `.zip`、`.jar`、`.wipix` ファイルを用意します。ゲームが 1 本だけ入った ZIP は解凍せずに使います。
2. ゲーム一覧が空の場合は **Add a file** を選びます。すでにゲームがある場合は **Add** からファイルかフォルダーを選べます。
3. 一覧でゲームをタップすると起動します。詳しい情報はゲームを長押しして **Game details** を選ぶと表示されます。同じタイトルでも通信事業者や版によって動作が異なります。見つからない場合は上のフィルターを **All** に戻してください。

[初めての方へ](../../docs/GETTING_STARTED.md#quick-start-in-english) · [ゲームカタログ](https://wipix.valiostudio.com/en/games/) · [RetroBook 攻略情報](https://retrobook.valiostudio.com/) · [テスト版をお使いの方へ](../../docs/TESTING.md#english)

## 操作を自分に合わせる

- **携帯電話風のメニューを使う**
  **Settings → App appearance** で 2G 携帯電話を選びます。端末テーマ 6 種類と通信事業者風のゲーム一覧 3 種類を組み合わせられます。DS Lite・DSi のホームにも戻せます。
- **ゲーム画面を広くする**
  数字キーを折りたたむか、一時停止メニューで 2G ステータスバーを隠します。正方形の端末では携帯電話メニューの仮想キーが自動で隠れます。
- **タッチキーを動かす**
  **Settings → Screen & keypad** で縦・横画面ごとに配置と大きさを調整します。不透明度が 0% でもタッチは有効です。
- **物理ボタンを割り当てる**
  **Settings → Key mapping** でゲームパッドやキーボードのボタンを携帯電話のキーに割り当てます。共通設定とゲーム別の設定を使い分けられます。[コントローラーガイド](../../docs/HANDHELDS.md#english)

タッチキーとゲーム中の振動は **Settings** で個別に調整できます。

## セーブデータを守る

ゲーム内でセーブしてから通常の手順で終了します。更新時は **アンインストールせず** Google Play から上書きしてください。機種変更の前にゲームを長押しして `.wipixsave` を書き出し、元のゲームファイルと一緒に保管します。設定で自動バックアップ先も選べます。仮想電話番号を使う KTF ゲームの新しいバックアップは 0.1.122 以降で復元してください。

## 困ったときは

- **初回起動時にゲームが閉じる場合** 端末の再起動を促すメッセージが出てゲームが閉じたら、一覧から同じゲームをもう一度開いてみてください。
- **接続画面から進まない場合** サービスが終了したサーバーを待っていることがあります。接続シミュレーションが有効な場合はゲームを終了し、一覧でゲームを長押しして **Start once without simulation** を選びます。元のサーバーでの認証・購入・追加ダウンロードが必要な箇所では進めないことがあります。
- **ボタンが意図どおりに動かない場合** **Key mapping** のキーテストで入力とゲーム別の設定を確認してください。
- **報告に含める情報** 端末名、Android と WIPI-X のバージョン、ゲームの版、再現手順を記載してください。投稿は公開されます。個人情報、ゲーム本体、セーブデータ、非公開リンクの掲載は避け、画像のタイトル・アイコン・プレイ画面は隠してください。

[不具合報告](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [コントローラーの問題](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [ゲームの要望・投票](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [サポート](../../SUPPORT.md)

公式のインストールと更新は Google Play 限定です。このリポジトリの[リリース情報](https://github.com/hun99999/wipi-x-releases/releases)はアプリ内の更新案内にも使われます。対応 ABI は `arm64-v8a`、`armeabi-v7a`、`x86_64` です。

[公式サイト](https://wipix.valiostudio.com/) · [WIPI-X について](https://wipix.valiostudio.com/en/about/) · [プライバシー](https://wipix.valiostudio.com/privacy/) · [メールで問い合わせる](mailto:wipix@valiostudio.com)
