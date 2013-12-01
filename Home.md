ソフトバンクで使えるMms.apk
* 絵文字対応
* カスタムUser-Agent
* メールアドレス補完、インテント起動
* リッチテキストメール文字化け対策
* クイックリプライ
* ジェスチャーテンプレート
* 非root端末にユーザーアプリとしてインストール可

![絵文字](https://dl.dropbox.com/s/e54lpx3y1tgptgf/emoji.jpg)　
![カスタムUser-Agent](https://dl.dropbox.com/s/f02dpizz97vkbfp/user-agent.jpg)　
![ジェスチャーテンプレート](https://dl.dropbox.com/s/lb4v2wxfoi84439/gesture.jpg)
***
### Android 4.4 (kitkat)用
[Mms-cm-11.0-mod.apk](https://www.dropbox.com/sh/02tv3nyjillbocv/E9lEmZYy-h) (2013/11/30更新)
* CyanogenMod 11.0 ベース
* パッケージ名はcom.android.mmsのまま (Nexus 5 Stock ROMに入っていないので)
* 絵文字対応(cm10から移植)
* その他、↓と同じ

***
### Android 4.3 (jb-mr2)用
[Mms-cm-10.2-mod.apk](https://www.dropbox.com/sh/0vu792uctx9ibvx/z5ZFEAeXYc) (2013/10/19更新)
* CyanogenMod 10.2 ベース
* non-cm版(CyanogenMod以外のROM向け)のみ以下変更
 * GestureLibrary取り込み (不要だったかも…)
 * ブラックリスト機能削除
 * パッケージ名をcom.android.mms2に変更 (ユーザーアプリとしてインストール可)
* その他、↓と同じ

***
### Android 4.2 (jb-mr1)用
[Mms-cm-10.1-mod.apk](https://www.dropbox.com/sh/ifda1xor4svj85s/gbXOjYTFQN) (2013/12/01更新)
* CyanogenMod 10.1 ベース
* パッケージ名をcom.android.mms2に変更 (ユーザーアプリとしてインストール可)
* その他、↓と同じ

[Mms-aokp-jb-mr1-mod.apk](https://www.dropbox.com/sh/dka9q4920equqiz/6ntrVJ9eIh) (2013/06/25更新)
* AOKP jb-mr1 ベース
* パッケージ名はcom.android.mmsのまま (/system/app/Mms.apkと差し替え要)
* <strike>絵文字コードをSoftBank private Unicode emoji code pointsに変更</strike> → SoftBank絵文字コード選択オプション(cm10.1から移植)をAOKPにmerge
* 絵文字をカーソル位置に挿入するように修正(cm10から移植) → AOKPにmerge
* カスタムUser-Agentオプション追加(cm7から移植) → AOKPにmerge
* <strike>Enterキーで送信する/しないオプション追加(cm7から移植)</strike> → AOKPに別実装(ソフトキーボードタイプ)がmergeされたためrevert
* 添付画像リサイズ max 640x480 -> 1300x1300に変更
<br>
（以下、【Google】 Galaxy Nexus Global 【Samsung】 Part2 [>>455](http://anago.2ch.net/test/read.cgi/smartphone/1326612375/455)氏のソースからmerge）
* [Yahooメールとかのリッチテキストメール文字化け対策](http://blog.takuo.jp/2010/09/yahoo-rich-text-mail-mmsapk.html)(takuo氏の2.x向けから移植)
* メールアドレスのインテントで起動
* 送信先候補にメールアドレスを追加