chaika-api 1.6.3 リリースノート
-------------------------------

chaika 1.6.3 を基にして、2ch API サポートをはじめ幾つかの機能を追加したカスタム版 chaika です。そのほか、オリジナル版では未修正の不具合も幾つか修正されています。

この chaika-api の制作は、オリジナル版 chaika の開発者とは全く別の者が行なっています。オリジナル版 chaika の開発者は、この chaika-api への直接的な関与はしておりません。特に 2ch API に関わる問い合わせなどをオリジナル版の開発者へは送らないでください。


### 使用上の注意

この chaika-api は、オリジナル版 chaika とは別のアドオンとして Firefox に認識され、オリジナル版との共存はできません。そのため、**インストール前に必ず、アドオンマネージャにてオリジナル版 chaika を削除してください**。ログや設定などは全てそのまま引き継がれます。

2ch API サポートは非公式対応となっており、2ch API 機能を働かせるには所定のAPIキーを入力する必要があります。初めて 2ch API 機能を使用する際には、[[2ch API 拡張の説明|付属文書(README)]] を参照の上、必要な初期設定を行なってください。


### 制限事項など

このバージョンの chaika-api は、マルチプロセス Firefox (Electrolysis, e10s) では正常に動作しません（「アドレスのプロトコルが不明です」などのエラーが表示されます）。設定で無効にできる場合はマルチプロセスモードを無効にして使用するか、マルチプロセスでも正常に動作する [[chaika-api 1.8.x|chaika api 1.8.x リリースノート]] 以降のバージョンをお使いください。


### 公式サイト（一次配布元）

>chaika-api Wiki  
>https://github.com/masami-dev/chaika-api/wiki


### 更新履歴

#### [chaika-api 1.6.3.14](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.14) - 2018/09/04

* 2ch API の設定「APIサーバーURL」のホスト名を api.5ch.net へ変更 ([[2ch API extension v0.14|付属文書(README)#更新履歴]])
* 2ch API の設定でアクセス拒否の対象となっている User-Agent に対して警告を出すようにした
* 板一覧データ BBSMENU を 5ch.net ドメインのURLで取得するように変更
* 組み込みの検索機能の request URL を最新のものに更新した
* そのほか、5ch.net ドメイン対応に関する小規模な修正を行なった

#### [chaika-api 1.6.3.13.1](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.13.1) - 2017/10/04

* 2ch API の設定「API対象ドメイン」に 5ch.net を追加
* 5ch.net ドメインを 2ch.net の別名として認識させるようにした

#### [chaika-api 1.6.3.13](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.13) - 2017/06/20

* 2ch API の設定に「API対象ドメイン」の項目を追加 ([[2ch API extension v0.13|付属文書(README)#更新履歴]])
* https: の板URL・スレッドURLを http: に修正して開くオプションを追加
* chaika履歴の保存期間をデフォルトで60日に制限するようにした
* 板のURLで index.html などで終わるものも認識するようにした
* 新着レス取得のとき希にログが壊れることがある不具合を修正
* 2ch.net でサーバ移転を検知できないケースが出てきたのを修正
* スレッド表示で日本語文字と ttp:// が隣接していると文字化けする場合があるのを修正
* あぼーんの設定ファイルについてLF以外の改行コードでも正常に認識するようにした
* ログマネージャにてダブルクリックでスレッドを開けるようにした
* ログマネージャにてキーボードでスレッドを開けるようにした（Enter，Ctrl+Enter）
* スレ一覧・ログマネージャのリストを昇順降順交互にソート順が切り替わる一般的な形式にした
* スレ一覧で Ctrl+Enter を押し続けると同じスレッドがいくつも開かれる現象を修正
* Firefox 55 以降でスキンから書き込みウィザードを開けない不具合を修正

#### [chaika-api 1.6.3.12.3](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.12.3) - 2017/04/11

* https: で始まるスレッドURL・板URLを認識できるようにした
* BBSMENU の読み込みで // で始まるURLも正常に認識できるようにした
* サーバの移転先URLを正しく認識できない場合があるのを修正

#### [chaika-api 1.6.3.12.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.12.2) - 2017/03/15

* まちBBSの http://machi.to/ で始まる URL を認識できるようにした
* まちBBSのスレッドURLに対してスレッドリダイレクタが働いていなかった不具合を修正
* Firefox 50 以降でスレ一覧・ログマネージャからの drag&drop ができない不具合を修正
* Firefox 53 以降でスレッドリダイレクタの回避ができなくなる不具合を修正
* Firefox 53 以降でスキンから書き込みウィザードを開けない不具合を修正
* Firefox 54 以降で chaika 独自のプロキシ設定をするとネットワークエラーになるのを修正
* そのほか、通常の使用状態では表面化しにくい細かな不具合をいくつか修正

#### [chaika-api 1.6.3.12.1](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.12.1) - 2016/03/16

* chaikaサイドバー板一覧リストを複数選択動作できるようにした
* 2ch.netの新サーバでdat落ちしたスレッドへのアクセスが「エラー:404」と表示されるのを修正
* Firefox 48 以降で板やスレッドの読み込みが全くできなくなる不具合を修正

#### [chaika-api 1.6.3.12](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.12) - 2016/03/08

* 2ch API 拡張部分について、機能の見直しと修正を行いました ([[2ch API extension v0.12|付属文書(README)#更新履歴]])
* chaikaサイドバー板一覧にてキーボードで板を開けるようにした（Enter，Ctrl+Enter）
* サイドバー板一覧リストを複数選択できないタイプへ変更（複数選択できても動作しないため）
* スレ一覧で「シングルクリックで開く」が有効の時はカーソルをリンクポインタにするようにした
* スレ一覧・ログマネージャにてフォーカスのあるスレッドが選択状態として扱われる不具合を修正
* スレ一覧・ログマネージャにてキーボードでコンテキストメニューを開けない場合があるのを修正
* 板・スレッドに対するコンテキストメニューが上下矢印キーで項目を選択できなかったのを修正
* 板一覧・スレ一覧のフォントサイズを変更したとき即座に反映されない場合があるのを修正
* 「常に最前面にする」が有効のときに書き込みウィザードを複数開くと競合状態になる現象を修正
* 将来的に廃止予定とされている Javascript の要素（構文・メソッドなど）を除去
* そのほか、通常の使用状態では表面化しにくい細かな不具合をいくつか修正

#### [chaika-api 1.6.3.11.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.11.2) - 2016/01/24

* Firefox 46 以降でスレッド表示が 404 Not Found となり動作しない不具合を修正
* トリップキーに&<>◆などがあると正しいトリップがプレビューに表示されない現象を修正
* Firefox 17 で書き込みウィザードが動かなくなっていたのを修復

#### [chaika-api 1.6.3.11.1](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.11.1) - 2015/12/24

* アドオンマネージャによるアドオン自動更新が有効になりました（自動更新は次バージョンから）
* サイドバーのメニューに chaika-api の組み込みリリースノートを開くリンクを追加
* Firefox 40 以降であぼーんマネージャのリスト内容が表示されなくなっていたのを修正
* Firefox 44 以降でスレ一覧などのコンテキストメニューが効かなくなっていたのを修正

#### [chaika-api 1.6.3.11](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.11) - 2015/12/10

chaika-api 1.6.3 系最初のバージョン。chaika 1.6.3 ベース。  
末尾の (XXX.zip) という表記は、[公式アップローダー](http://bbs2ch.osdn.jp/uploader/upload.php) にあるパッチが元になっていることを表します。

* 2ch API サポートの追加 (2ch API extension v0.11a)
* サイドバーのスレッド検索に ff2ch.syoboi.jp を追加 ([767.zip](http://bbs2ch.osdn.jp/uploader/img/767.zip))
* 2ch.net と bbspink.com ドメインの BE 2.0 ログインに対応 ([818.zip](http://bbs2ch.osdn.jp/uploader/img/818.zip))
* 外部板に対する動作を2chと同等にできる機能を追加 ([819.zip](http://bbs2ch.osdn.jp/uploader/img/819.zip))
* スレタイの [転載禁止] ©2ch.net などを消去して表示できる機能を追加 ([833.zip](http://bbs2ch.osdn.jp/uploader/img/833.zip))
* defaultmail.txt/defaultname.txt で適用対象を指定できるようにした ([833.zip](http://bbs2ch.osdn.jp/uploader/img/833.zip))
* スレッドタイトルの©マークが正常に表示されない現象を修正 ([833.zip](http://bbs2ch.osdn.jp/uploader/img/833.zip))
* スレ一覧などの右メニューから「ブラウザで開く」を選んでもchaikaで開いてしまう不具合を修正
* 板URLリンクを右クリックして「リンク先を chaika で開く」を選んでも反応しない不具合を修正
* スレ一覧上部の板名表示が一部の2ch実況板では「実況せんかいｺﾞﾙｧ！」となるのを修正
* サーバーによってdat落ちを認識できず正しく過去ログを取得できない問題を修正

