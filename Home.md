chaika-api
==========

Firefox に 2ch専用ブラウザ相当の機能を追加するアドオンである [chaika](https://github.com/chaika/chaika) に、非公式な 2ch API サポート機能を組み込もうというプロジェクトです。

2ch専用ブラウザの新仕様である 2ch API は、2015/03/03 から本格運用が始まりましたが、2chの運営関係者は chaika に対しては 2ch API の使用を認めませんでした。これを受けて、chaika では 2ch API はサポートせず、代わりに他の2ch互換掲示板を広くサポートする方向へ転換し引き続き開発が進められています。

2ch.net/bbspink.com では 2015/03/13 以降、従来のdat直接アクセスによるログ取得はできなくなり、2ch API 対応専用ブラウザ以外からのアクセスは遮断されました。これ以降、chaika で 2ch.net/bbspink.com のスレッドを表示するには、[2ch専用ブラウザを補佐するローカルプロクシ](http://prokusi.wiki.fc2.com/)を併用する方法がありますが、もう一つの解決策として、chaika そのものに直接 2ch API サポート機能を組み込もうというのがこのプロジェクトです。


“非公式”です
--------------

この 2ch API サポートは、[解析資料](http://prokusi.wiki.fc2.com/wiki/API%E4%BB%95%E6%A7%98) を元にした実装であり、2ch運営関係者の承認を受けたものではありません。そのため、2ch API へのアクセスに必要となる「鍵(キー)」が含まれておりません。

動作に必要な鍵は、使用者個人個人で入手した上で、設定画面にて入力（初期設定）する必要があります。また、その鍵の入手方法についての問い合わせには、回答を致しかねます。

もう一つ、これは chaika の公認（公式）プロジェクトでもありません。少なくとも現時点においては、chaika では 2ch API はサポートしないという開発方針をとっています。このような状況を受け、これまで bbs2chreader/chaika に関わった開発者とは全く関係のない人物が（勝手に）行なっているプロジェクトです。

chaika の現在の開発者であるnodaguti氏を含め、bbs2chreader/chaika の作成者・開発者・寄付者/貢献者とされる方々は、このプロジェクトには一切関与しておりません。


現時点でのリリース物
--------------------

####2ch API 拡張パッチ for chaika

chaika-1.7.3 および chaika-1.6.3 専用。chaika のプログラムコードを直接改造して 2ch API サポート機能を組み込むものです。

* **[api011.zip](files/api011.zip)** - v0.11 2015/06/29 - MD5:9eda9b4942fb886a88d3d922d4260e7a


サポートなど
------------

この chaika-api に関する情報交換は、以下の場所にて行われています(2015/11/24現在)。開発者のハンドル名は「masami ◆U7rHG6DINI」です。

以下の「chaika 2chAPI対応パッチスレ ★2」の方は、規制のため開発者が書き込みできない状態が続いています（2015/11/24現在）。こちらの方に開発者に向けたメッセージを書き込まれても、対応できません。

>chaika 2chAPI対応パッチスレ ★2  
>http://jbbs.shitaraba.net/bbs/read.cgi/computer/44179/1432137818/  
>bbs2chreader/chaika Part49  
>http://anago.2ch.net/test/read.cgi/software/1434991857/


GitHub のブランチ構成
---------------------

#### [develop+api](https://github.com/masami-dev/chaika-api/tree/develop+api) ブランチ

[chaika の開発ブランチ(develop)](https://github.com/chaika/chaika/tree/develop) に対して、上記の「2ch API 拡張パッチ」を適用したものです。トップの README.md には、ベースとなっている chaika 開発ブランチのコミットハッシュ・日時などを追加してあります。

chaika の開発状況（内部の仕様変更など）に応じて 2ch API 拡張パッチの方を修正したり、2ch API 拡張パッチそのものの小規模な改良などをこのブランチで行なっています。

[chaika 本家の開発ブランチ(develop)](https://github.com/chaika/chaika/tree/develop) とは常に同期しているわけではございません。本家開発ブランチの作業状況にもよりますが、概ね1～2週間間隔で同期を行なっています。
