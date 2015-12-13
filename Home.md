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

chaika の現在の開発者であるnodaguti氏を含め、bbs2chreader/chaika の作成者・開発者・寄付者/貢献者とされる方々は、このプロジェクトには一切関与しておりません。


プロジェクトのリリース物
------------------------

#### chaika-api

[オリジナル版 chaika](https://github.com/chaika/chaika) を基に、当プロジェクトで独自に開発した 2ch API サポートコードを組み込んでアドオンパッケージとしてまとめた、カスタム版 chaika です。2ch API 機能の追加だけでなく、オリジナル版では未修正の不具合も幾つか修正されています。

アドオンパッケージは Mozilla プロジェクトからの事前審査およびコード署名を受けていますので、アドオン署名が必要なバージョンの Firefox でも問題なく使用できます。

オリジナル版 chaika とは別のアドオンとして Firefox に認識されますので、インストール前に必ず、アドオンマネージャにてオリジナル版 chaika を削除してください。

* **[chaika-api 1.8.0.11.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.0.11.2)** - 2015/12/13 - chaika 1.8.0 ベース - Firefox 38～ に対応
* **[chaika-api 1.7.3.11](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.7.3.11)** - 2015/12/11 - chaika 1.7.3 ベース - Firefox 24～43 に対応（※）
* **[chaika-api 1.6.3.11](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.11)** - 2015/12/11 - chaika 1.6.3 ベース - Firefox 17～43 に対応（※）

（※）chaika 1.7.3/1.6.3 ベースのバージョンは、Firefox 44 以降で使用すると一部の機能が動作しないなどの現象が発生します。

#### 2ch API 拡張パッチ

chaika 1.7.3/1.6.3 向け。オリジナル版の chaika を直接改造して 2ch API サポート機能を組み込むためのパッチキットです。

プロジェクトのリリースは上記の chaika-api へ移行しましたので、今後はパッチキットとしてのリリース予定はありません。過去のバージョンは [[旧バージョン保管所]] で公開しております。


サポートなど
------------

この chaika-api に関する情報交換は、以下の場所にて行われています(2015/12/14現在)。開発者のハンドル名は「masami ◆U7rHG6DINI」です。

以下の「chaika 2chAPI対応パッチスレ ★2」の方は、規制のため開発者が書き込みできない状態が続いています（2015/12/14現在）。こちらの方に開発者に向けたメッセージを書き込まれても、対応できません。

>bbs2chreader/chaika Part49  
>http://anago.2ch.net/test/read.cgi/software/1434991857/  
>chaika 2chAPI対応パッチスレ ★2  
>http://jbbs.shitaraba.net/bbs/read.cgi/computer/44179/1432137818/

