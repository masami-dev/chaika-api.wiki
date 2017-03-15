更新ログ
--------

## 2017年03月15日（chaika-api [1.8.1.12.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.8.1.12.2)/[1.7.3.12.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.7.3.12.2)/[1.6.3.12.2](https://github.com/masami-dev/chaika-api/releases/tag/chaika-api-1.6.3.12.2)）

Firefox のバージョンアップに伴って新たに発生した不具合への対応が主な修正点です。1.8.1.12.2 には、http://potato.2ch.net/test/read.cgi/software/1456242876/56 にて提供されたパッチを統合しました。

#### 主な不具合修正（３バージョン共通）

* まちBBSの http://machi.to/ で始まる URL を認識できるようにした
* Firefox 50 以降で、スレ一覧・ログマネージャからの drag&drop ができない不具合を修正  
→http://potato.2ch.net/test/read.cgi/software/1333972010/655-658
* Firefox 54 以降で、chaika 独自のプロキシ設定をするとネットワークエラーになるのを修正  
→http://potato.2ch.net/test/read.cgi/software/1456242876/658-663
* 時々ブラウザコンソールに NS_BASE_STREAM_CLOSED 関連のエラーが表示される現象を修正  
ずっと謎だったのですが原因がわかったので修正しました（無害なエラーです）  
→http://potato.2ch.net/test/read.cgi/software/1334239118/390

#### 不具合修正（1.7.3.12.2 と 1.6.3.12.2）

* まちBBSのスレッドURLに対してスレッドリダイレクタが働いていなかった不具合を修正
* Firefox 53 以降で、スレッドリダイレクタの回避が不可能になる不具合を修正
* Firefox 53 以降で、スキンから書き込みウィザードを開けない不具合を修正

#### 不具合修正（1.8.1.12.2）

* 2ch.net の発言数集計ページ stat.2ch.net/SPARROW/ が板と誤認識されていたのを修正
* デフォルトスキンでまれにポップアップが勝手に閉じる事がある不具合に対処
* デフォルトスキンでマウスオーバー時にポップアップが多重に開かれる事があるのを修正
<!-- dummy comment -->
* Firefox 53 以降で板URLをchaika表示へリダイレクトできない現象について対処  
→http://jbbs.shitaraba.net/bbs/read.cgi/computer/44179/1456142435/295

	これは、Firefox のセキュリティ強化の影響で http:// から chrome:// URL へのリダイレクトが認められなくなったことによるものです。ブラウザコンソールを開いておくと、はっきりとその旨のエラーメッセージが出ます。

	この制限を直接的に回避する方法が見つからなかったので、板URLはいったん旧来の chaika://board/～ へリダイレクトさせ、それをさらに chrome://chaika/content/board/page.xul?url=～ で読み込みし直すという方法に変更しました。この方法の副作用として、chaika://board/～ の URL が Firefox の閲覧履歴に残ってしまいますがご了承ください。苦肉の策です。

#### 機能追加（1.8.1.12.2 のみ）

* URLリダイレクタの動作対象をスレッドURLのみにする設定項目を新たに追加

	上述のように、板URLのchaika表示へのリダイレクトは、セキュリティ上の理由で今後また動作しなくなる可能性もあり、また、板でないURLを板と誤認識する可能性もあるなど、いろいろと問題も多いため、chaika 1.7.3 までと同様にスレッドURLのみをリダイレクト対象にするオプションを追加しました。chaika の「設定」→「ブラウザ」 にあります。

* ログマネージャにデータベース修復（DATインポート）機能を追加

	詳しくは、[[chaika-api 1.8.1 リリースノート|chaika api 1.8.x リリースノート]] を参照してください。現時点ではいくつか制限がありますが、他の専ブラで取得したログを chaika で表示するという目的は果たせますのでご活用ください。このパッチを[提供くださった方](http://potato.2ch.net/test/read.cgi/software/1456242876/56)に感謝いたします。

