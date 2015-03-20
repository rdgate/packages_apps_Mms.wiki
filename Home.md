# ソフトバンクで使えるMms.apk
## 概要
* Android 4.2 / 4.3 / 4.4 / 5.0 / 5.1用
* 宛先メールアドレス候補表示
* メールアドレスインテント対応
* リッチテキスト文字化け対策
* メッセージ編集中に改行可
* クイックリプライ
* メッセージテンプレート  
* etc...

[![Lollipop](https://dl.dropbox.com/s/x2slehnz4whd493/small.jpg)](https://dl.dropbox.com/s/z00547z63grmaee/large.jpg)　
<!--
[![スピーチバブルテーマ](https://dl.dropbox.com/s/9wtkzhdiqwyziqc/bubbles.jpg)](https://dl.dropbox.com/s/hvvv6nkyo7qq3xh/bubbles-large.jpg)　
[![ブルーバブルテーマ](https://dl.dropbox.com/s/wtk6qlb143iumxe/blue-bubbles.jpg)](https://dl.dropbox.com/s/pjcf2pw93rvdemh/blue-bubbles-large.jpg)　
[![ダークバブルテーマ](https://dl.dropbox.com/s/vghgulpt925pwo5/inverted-bubbles.jpg)](https://dl.dropbox.com/s/2eil2pl8rdmlbw9/inverted-bubbles-large.jpg)　
[![絵文字](https://dl.dropbox.com/s/tsfjvqzp15ex32r/emoji.jpg)](https://dl.dropbox.com/s/05wpodl8kzh629k/emoji-large.jpg)　
[![オリジナルテーマ](https://dl.dropbox.com/s/lu93smn8pqoq3ki/original.jpg)](https://dl.dropbox.com/s/922seigvlq0t94x/original-large.jpg)　
[![カスタムUser-Agent](https://dl.dropbox.com/s/1n8c6sqvtza33tu/user-agent.jpg)](https://dl.dropbox.com/s/wkqy90zr5muy9wa/user-agent-large.jpg)　
[![ジェスチャーテンプレート](https://dl.dropbox.com/s/n7nwgrwrvd85o2u/gesture.jpg)](https://dl.dropbox.com/s/77bpotwz81ifddb/gesture-large.jpg)
-->

## SoftBankメール3.10との比較
項目|SoftBankメール|Mms.apk
---|:-:|:-:
MMSサイズ上限|2MB|300kB
WiFiのみで送受信|○ (Lollipopでは×)|×

## インストール方法
提供元不明のアプリのインストールを許可すれば、通常はMms.apkをユーザーアプリとしてインストールできます。  
システムに既にMms.apkが存在する場合は、リカバリからUpdate-Mms.zipをフラッシュし、起動後にアプリのデータを一度削除してください。

## Android 5.1 (lollipop-mr1)
###[Mms-lollipop-mr1-mod](https://www.dropbox.com/sh/7uu69waw323qkof/AAB1Ziq2pc5RVbAYN5Vcl840a?dl=0) (2015/03/19更新)
* Euphoria-OS ベース
* その他、ほぼ↓と同じ

## Android 5.0 (lollipop)
###[Mms-cm-12.0-mod](https://www.dropbox.com/sh/qzsxeo8qgyfqnur/AACt8qSTR4pq-wCQ_itefruUa?dl=0) (2015/02/11更新)
* CyanogenMod 12.0 ベース
* cm12専用 (他のROMでは動きません)
* その他、ほぼ↓と同じ

###[Mms-lollipop-mod](https://www.dropbox.com/sh/z6p00xqzzv96xmg/AACp1iA8-ZN0pdbGTv7JFuo3a?dl=0) (2015/02/11更新)
* Euphoria-OS ベース
* どのROMでも動作可
* cm12のパッチを適当にcherry-pick
* 不具合修正など
* その他、ほぼ↓と同じ

## Android 4.4 (kitkat)
###[Mms-cm-11.0-mod](https://www.dropbox.com/sh/02tv3nyjillbocv/E9lEmZYy-h) (2014/03/15更新)
* CyanogenMod 11.0 ベース
* パッケージ名はcom.android.mmsのまま (Nexus 5 Stock ROMに入っていないので)
* 絵文字対応 (cm10から移植)
* cm11のエンター入力で改行できない不具合を修正
* メッセージ編集メニューに「連絡帳情報の挿入」を追加
* その他、ほぼ↓と同じ

## Android 4.3 (jb-mr2)
###[Mms-cm-10.2-mod](https://www.dropbox.com/sh/0vu792uctx9ibvx/z5ZFEAeXYc) (2014/02/28更新)
* CyanogenMod 10.2 ベース
* パッケージ名をcom.android.mms2に変更
* ブラックリスト非対応ROMでも動作可 (cm11から移植、non-cm版を統合)
* その他、ほぼ↓と同じ

## Android 4.2 (jb-mr1)
###[Mms-cm-10.1-mod](https://www.dropbox.com/sh/ifda1xor4svj85s/gbXOjYTFQN) (2014/02/28更新)
* CyanogenMod 10.1 ベース
* スピーチバブルテーマを追加
* ダークテーマ版追加
* 宛先に国際電番等を入力したときのオートコンプリート不具合を修正
* Email宛先チップをクリックしたときEmail候補を表示
* アバター非表示オプション追加 (会話リスト/メッセージスレッド)
* タイムスタンプに曜日を表示
* その他、ほぼ↓と同じ

###[Mms-aokp-jb-mr1-mod](https://www.dropbox.com/sh/dka9q4920equqiz/6ntrVJ9eIh) (2013/06/25更新)
* AOKP jb-mr1 ベース
* パッケージ名はcom.android.mmsのまま (/system/app/Mms.apkと差し替え要)
* SoftBank絵文字コード選択オプション (cm10.1から移植、AOKPにcommit済)
* 絵文字をカーソル位置に挿入するように修正 (cm10から移植、AOKPにcommit済)
* カスタムUser-Agentオプション追加 (cm7から移植、AOKPにcommit済)
* 添付画像リサイズ max 640x480 -> 1300x1300に変更
<br>
（以下、【Google】 Galaxy Nexus Global 【Samsung】 Part2 [>>455](http://anago.2ch.net/test/read.cgi/smartphone/1326612375/455)氏のソースをmerge）
* [Yahooメールとかのリッチテキストメール文字化け対策](http://blog.takuo.jp/2010/09/yahoo-rich-text-mail-mmsapk.html)(takuo氏の2.x向けから移植)
* メールアドレスのインテントで起動
* 送信先候補にメールアドレスを追加