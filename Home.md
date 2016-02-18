chaika-api
==========

Firefox に 2ch専用ブラウザ相当の機能を追加するアドオンである [chaika](https://github.com/chaika/chaika) に、非公式な 2ch API サポート機能を組み込むプロジェクトです。

2ch専用ブラウザの新仕様である 2ch API は、2015/03/03 から本格運用が始まりましたが、2chの運営関係者は chaika に対しては 2ch API の使用を認めませんでした。これを受けて、chaika では 2ch API はサポートせず、代わりに他の2ch互換掲示板を広くサポートする方向へ転換しました。

2ch.net/bbspink.com では 2015/03/13 以降、従来のdat直接アクセスによるログ取得はできなくなり、2ch API 対応専用ブラウザ以外からのアクセスは遮断されました。これ以降、chaika で 2ch.net/bbspink.com のスレッドを表示するには、[2ch専用ブラウザを補佐するローカルプロクシ](http://prokusi.wiki.fc2.com/)を併用する方法がありますが、もう一つの解決策として、chaika そのものに直接 2ch API サポート機能を組み込もうというのがこのプロジェクトです。


“非公式”です
--------------

この 2ch API サポートは、[解析資料](http://prokusi.wiki.fc2.com/wiki/API%E4%BB%95%E6%A7%98) を元にした実装であり、2ch運営関係者の承認を受けたものではありません。そのため、2ch API へのアクセスに必要となる「鍵(キー)」が含まれておりません。

動作に必要な鍵は、使用者個人個人で入手した上で、設定画面にて入力（初期設定）する必要があります。また、その鍵の入手方法についての問い合わせには、回答を致しかねます。

もう一つ、これは chaika の公認（公式）プロジェクトでもありません。少なくとも現時点においては、chaika では 2ch API はサポートしないという開発方針をとっています。このような状況を受け、これまで bbs2chreader/chaika に関わった開発者とは全く関係のない人物が（勝手に）行なっているプロジェクトです。

chaika の現在の開発者であるnodaguti氏を含め、bbs2chreader/chaika の作成者・開発者・寄付者/貢献者とされる方々は、このプロジェクトには関与しておりません。


プロジェクトのリリース物
------------------------

#### chaika-api

[オリジナル版 chaika](https://github.com/chaika/chaika) を基に、当プロジェクトで独自に開発した 2ch API サポートコードを組み込んでアドオンパッケージとしてまとめた、カスタム版 chaika です。2ch API 機能の追加だけでなく、オリジナル版では未修正の不具合も幾つか修正されています。

アドオンパッケージは Mozilla プロジェクトのコード署名が付加されていますので、アドオン署名が必要なバージョンの Firefox でも問題なく使用できます。

オリジナル版 chaika とは別のアドオンとして Firefox に認識されますので、インストール前に必ず、アドオンマネージャにてオリジナル版 chaika を削除してください。

* **[chaika-api 1.8.0.11.6](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.0.11.6)** - 2016/02/19 - chaika 1.8.0 ベース - Firefox 38～ に対応
* **[chaika-api 1.7.3.11.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.7.3.11.2)** - 2016/01/24 - chaika 1.7.3 ベース - Firefox 24～ に対応（※）
* **[chaika-api 1.6.3.11.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.11.2)** - 2016/01/24 - chaika 1.6.3 ベース - Firefox 17～ に対応（※）

（※）chaika 1.7.3/1.6.3 ベースのバージョンは、マルチプロセス Firefox (Electrolysis, e10s) では正常に動作しません。

#### 2ch API 拡張パッチ

chaika 1.7.3/1.6.3 向け。オリジナル版の chaika を直接改造して 2ch API サポート機能を組み込むためのパッチキットです。

プロジェクトのリリースは上記の chaika-api へ移行しましたので、今後はパッチキットとしてのリリース予定はありません。過去のバージョンは [[旧バージョン保管所]] で公開しております。

なお、オリジナル版 chaika に 2ch API サポートのみを追加した状態のソースコードは、[GitHub リポジトリ](#github-リポジトリのブランチ構成) から取得できます。それぞれのブランチのページへ行き Download ZIP ボタンをクリックしてください。


サポートなど
------------

#### Twitter

開発者の Twitter アカウントは [@masami_dev](https://twitter.com/masami_dev) です。この chaika-api のほか、chaika や Firefox に関わる話題などを扱っている専用アカウントです。

#### 掲示板

以下の場所を定期的に巡回しています（2016/01/14現在）。不具合の報告などはこちらでも構いませんが、掲示板での個別の回答はその必要性の高いもののみに限らせていただいています。掲示板での開発者のハンドル名は「masami ◆U7rHG6DINI」です。

>chaika 2chAPI対応パッチスレ ★2  
>http://jbbs.shitaraba.net/bbs/read.cgi/computer/44179/1432137818/  
>bbs2chreader/chaika Part49  
>http://anago.2ch.net/test/read.cgi/software/1434991857/


GitHub リポジトリのブランチ構成
-------------------------------

註：2016/01/11 にブランチ名を変更しました。旧）1.8.x+api → 新）1.8.x （1.7.3, 1.6.3 についても同様）／ 旧）develop+api → 新）develop-apionly 

#### [1.8.x](https://github.com/masami-dev/chaika-api/tree/1.8.x), [1.7.3](https://github.com/masami-dev/chaika-api/tree/1.7.3), [1.6.3](https://github.com/masami-dev/chaika-api/tree/1.6.3)

上の [プロジェクトのリリース物](#プロジェクトのリリース物) で説明されている [chaika-api](#chaika-api-1) の元となっているブランチです。

それぞれ、chaika 1.8.x系(現在の最新は[1.8.0](https://github.com/chaika/chaika/tree/release/1.8.0)), [1.7.3](https://github.com/chaika/chaika/tree/1.7.3), [1.6.3](https://github.com/chaika/chaika/tree/1.6.3) に対して、2ch API サポートコードの追加、2ch API に直接関係ない機能の追加、オリジナル版では未修正の不具合の修正、アドオンIDの変更などが行われています。

#### [1.8.x-apionly](https://github.com/masami-dev/chaika-api/tree/1.8.x-apionly), [1.7.3-apionly](https://github.com/masami-dev/chaika-api/tree/1.7.3-apionly), [1.6.3-apionly](https://github.com/masami-dev/chaika-api/tree/1.6.3-apionly)

こちらのブランチは、それぞれのバージョンの chaika に対して 2ch API サポートコードのみを追加した状態のものです。2ch API に関係しない変更は一切加えられておらず、アドオンIDもオリジナル版から変更されていません。

こちらのブランチには [1.8.0+api0.11a](https://github.com/masami-dev/chaika-api/tree/1.8.0+api0.11a) などのタグが付けられており、タグ名の +apiX.XX の数字部分は、そのソースコードに含まれている 2ch API サポートコード([[2ch API extension|付属文書(README)]])のバージョンを表します。現時点での最新は 0.11a です。

#### [develop-apionly](https://github.com/masami-dev/chaika-api/tree/develop-apionly)

オリジナル版 chaika の [開発ブランチ(develop)](https://github.com/chaika/chaika/tree/develop) に対して、2ch API サポートコードのみを追加した状態のものです。2ch API に関係しない変更は一切加えられておらず、アドオンIDもオリジナル版から変更されていません。

chaika の方と共に、2ch API サポートコードの方にもその時々で変更が加えられる先行開発用ブランチです。

オリジナル版の開発ブランチ(develop)とは常に同期しているわけではございません。トップの [README.md](https://github.com/masami-dev/chaika-api/blob/develop-apionly/README.md) には、ベースとなっている chaika 開発ブランチのコミットハッシュ・日時などが追加されています。

