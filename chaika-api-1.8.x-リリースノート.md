chaika-api 1.8.0 リリースノート
-------------------------------

chaika 1.8.0 を基にして、2ch API サポートを追加したカスタム版 chaika です。そのほか、オリジナル版では未修正の不具合も幾つか修正されています。

この chaika-api の制作は、オリジナル版 chaika の開発者とは全く別の者が行なっています。オリジナル版 chaika の開発者は、この chaika-api への直接的な関与はしておりません。特に 2ch API に関わる問い合わせなどをオリジナル版の開発者へは送らないでください。


### 使用上の注意

この chaika-api は、オリジナル版 chaika とは別のアドオンとして Firefox に認識され、オリジナル版との共存はできません。そのため、**インストール前に必ず、アドオンマネージャにてオリジナル版 chaika を削除してください**。ログや設定などは全てそのまま引き継がれます。

2ch API サポートは非公式対応となっており、2ch API 機能を働かせるには所定のAPIキーを入力する必要があります。初めて 2ch API 機能を使用する際には、[[2ch API 拡張の説明|付属文書(README)]] を参照の上、必要な初期設定を行なってください。


### 便利な小技(Tips)

#### スレタイの [転載禁止] ©2ch.net などを消去して表示する方法

置換マネージャに以下の内容を新規登録します。「条件」は設定しません。検索文字列は、<u>下線</u> の範囲だけを前後に空白が入らないようにコピー＆ペーストしてください。

- 置換の対象 → <u>スレタイ (subject.txt)</u> を次のように置換する
- 検索文字列 → <u>\s\*\\[(無断)?転載禁止\\]\s?|\s\*([©・\uFFFD]|\\(c\\)|&amp;(amp;)?(copy|#169|#65533);)(\d+ch\\.net|bbspink\\.com)\uFF65?|\t</u>
- 置換文字列 → 空欄のまま
- /a/ ・ Aa ・ 全て置換する → ３つともチェック(ON)


### 公式サイト（一次配布元）

>chaika-api Wiki  
>https://github.com/masami-dev/chaika-api/wiki


### 更新履歴

先頭の◎は、ベースとなっているオリジナル版 chaika に対する変更点であることを表します。

#### [chaika-api 1.8.0.11.5](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.0.11.5) - 2016/01/09

* ◎デフォルトスキンで画像ポップアップの上限サイズを設定できるようなった
* ◎デフォルトスキンで画像ポップアップが表示領域を超えないようにする設定項目が追加された
* ◎デフォルトスキンで騙し絵AAが正しく表示されないなど、AA表示に関する不具合が修正された
* ◎Firefox 46 で chaika スレッド表示が 404 Not Found となり動作しない不具合を修正
* ◎ログマネージャで正しい板名が表示されない場合がある不具合を修正
* ◎ログマネージャのスレッド一覧のカラム幅が不適切な配分になっていたのを修復した

#### [chaika-api 1.8.0.11.4](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.0.11.4) - 2016/01/03

* 前バージョンの修正で、開けないURLを稀にスレッドと誤認識するようになっていたのを再修正

#### [chaika-api 1.8.0.11.3](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.0.11.3) - 2015/12/30

* アドオンマネージャによるアドオン自動更新が有効になりました（自動更新は次バージョンから）
* サイドバーのメニューに追加されていた chaika-api ホームのリンクを除去
* ◎サイドバーのメニューに chaika-api の組み込みリリースノートを開くリンクを追加
* ◎chaikaで開けないURLに対してリダイレクタが働いてしまう不具合について再度修正
* ◎[CBM Custom BBS Menu](http://kita.jikkyo.org/cbm/) でサポートされている主要な掲示板を認識するようにした
* ◎設定の「外部板・BBSMENU取得元を追加する」ボタンが効いていなかった不具合を修正
* ◎そのほか、細かな不具合をいくつか修正

#### [chaika-api 1.8.0.11.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.0.11.2) - 2015/12/13

* ◎本来はchaikaで開けないURLに対してリダイレクタが働いてしまう不具合を修正
* 前バージョンの修正で「次のスレッドを検索する」が効かなくなっていたのを修復

#### [chaika-api 1.8.0.11.1](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.0.11.1) - 2015/12/12

* ◎hanabi.2ch.net など特定の名前のサーバにある板が板と認識されない不具合を修正
* ◎chaikaスレ一覧のURLで、?url= 以降をURLエンコードされていない形式に統一
* ◎板TOPブラウザ表示で「chaikaで開く」を選ぶと、URLにchaika_force_browser=1が残るのを修正
* 不具合報告テンプレートの関連アドオンリストに chaika-api が現れる現象を修正

#### [chaika-api 1.8.0.11](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.0.11) - 2015/12/10

chaika-api 1.8.x 系最初のバージョン。chaika 1.8.0 ベース。

* ◎2ch API サポートの追加 (2ch API extension v0.11a)
* ◎サイドバーのメニューに chaika-api プロジェクトホームへのリンクを追加
* ◎スレ一覧上部の板名表示が一部の2ch実況板では「実況せんかいｺﾞﾙｧ！」となるのを修正

