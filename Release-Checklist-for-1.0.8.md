## Confirm Droonga works well

* [ ] Run [initial tutorial](http://droonga.org/tutorial/1.0.8/groonga/) with droonga-engine and express-droonga on master and confirm they return the expected result.
* [ ] Run [dump-restore tutorial](http://droonga.org/tutorial/1.0.8/dump-restore/).
* [ ] Run [add-replica tutorial](http://droonga.org/tutorial/1.0.8/add-replica/).
* [ ] Run [plugin development tutorial of adapter](http://droonga.org/tutorial/1.0.8/plugin-development/adapter/). (not needed)
* [ ] Run [plugin development tutorial of handler](http://droonga.org/tutorial/1.0.8/plugin-development/handler/). (not needed)

## Publish packages

Gem

* [ ] droonga-engine http://rubygems.org/gems/droonga-engine
* [ ] droonga-client http://rubygems.org/gems/droonga-client (not needed)
* [ ] drntest http://rubygems.org/gems/drntest (not needed)
* [ ] drndump http://rubygems.org/gems/drndump (not needed)
* [ ] droonga-message-pack-packer-ruby http://rubygems.org/gems/droonga-message-pack-packer (not needed)
* [ ] grn2drn http://rubygems.org/gems/grn2drn (not needed)
* [ ] drnbench http://rubygems.org/gems/drnbench (not needed)

Npm

* [ ] droonga-http-server https://npmjs.org/package/droonga-http-server
* [ ] express-droonga https://npmjs.org/package/express-droonga

## Announce

### [ ] droonga.org

Update list of releases for tutorials and reference also!

 * http://droonga.org/news/2014/11/29/release.ja.html
 * http://droonga.org/news/2014/11/29/release.html

### [ ] groonga-talk

groonga-talk@lists.sourceforge.net

http://sourceforge.net/mailarchive/forum.php?forum_name=groonga-talk

```text
Subject: [ANN] Droonga 1.0.8


Hi,

Droonga project has been released Droonga 1.0.8:
  http://droonga.org/news/2014/11/29/release.html

What's Droonga?
-------------

Droonga is a distributed full text search engine, compatible to Groonga.
A Droonga cluster works like an HTTP server compatible to Groonga with the replication feature.

About this release
------------------

On this release, a front-end HTTP server works with multiple
back-end Droonga Engine nodes. Even if some Engine nodes die,
HTTP servers can work with remaining Engine nodes. For more
details, see the release entry:
  http://droonga.org/news/2014/11/29/release.html
```

### [ ] groonga-dev

groonga-dev@lists.sourceforge.jp

http://sourceforge.jp/projects/groonga/lists/archive/dev/

```text
Subject: [ANN] Droonga 1.0.8

Droonga開発チームの結城です。

本日、Droonga 1.0.8をリリースしました！

リリースアナウンスのエントリー:
  http://droonga.org/news/2014/11/29/release.ja.html

今回のリリースでは、フロントエンドのHTTPサーバがバックエンドとして
複数のDroonga Engineノードに接続できるようになりました。
クラスタ内のEngineノードが停止した場合でも、残ったEngineノードに
接続する形で動作し続けます。
詳細は上記のリリースアナウンスをご参照下さい。

Droongaは今後もさらに実装とドキュメントの整備を進め、完成度や実用性を
高めていく予定です。これからのDroongaにも、どうぞご期待下さい！
```

### [ ] blogroonga (en)

http://groonga.org/blog/

```textile
---
layout: post.en
title: Droonga 1.0.8 has been released
---

h2. Droonga 1.0.8 has been released

Today we've released "Droonga 1.0.8":http://droonga.org/news/2014/11/29/release.html .

Droonga is a distributed full text search engine, compatible to Groonga. The name is originated from "Distributed Groonga".

On this release, a front-end HTTP server works with multiple back-end Droonga Engine nodes. Even if some Engine nodes die, HTTP servers can work with remaining Engine nodes.

Now Droonga is under active development. Please try Droonga and join us to accelerate the development!
```

### [ ] blogroonga (ja)

http://groonga.org/ja/blog/

```textile
---
layout: post.ja
title: Droonga 1.0.8 をリリースしました
---

h2. Droonga 1.0.8 をリリースしました

"Droonga 1.0.8":http://droonga.org/news/2014/11/29/release.ja.html をリリースしました！

Droongaは、Groongaと互換性がある分散型の全文検索システムです。
「Distributed Groonga」に由来するその名が示す通り、DroongaはGroongaをベースに構築されています。

今回のリリースでは、フロントエンドのHTTPサーバがバックエンドとして
複数のDroonga Engineノードに接続できるようになりました。
クラスタ内のEngineノードが停止した場合でも、残ったEngineノードに
接続する形で動作し続けます。

Droonga は現在活発に開発が行われております。
興味を持たれた方は、試しに使ってみたり、ぜひ開発に参加してください！
```

### [ ] facebook

https://www.facebook.com/groonga

Share droonga.org entry with attractive message:

http://droonga.org/news/2014/11/29/release.html

```
Droonga 1.0.8 has been released!

Droonga is a scalable data processing engine, based on a stream oriented processing model. The name is originated from "Distributed Groonga".

On this release, a front-end HTTP server works with multiple
back-end Droonga Engine nodes. Even if some Engine nodes die,
HTTP servers can work with remaining Engine nodes.
```

http://droonga.org/news/2014/11/29/release.ja.html

```
Droonga 1.0.8 をリリースしました!

Droongaは、Groongaと互換性がある分散型の全文検索システムです。
「Distributed Groonga」に由来するその名が示す通り、DroongaはGroongaをベースに構築されています。

今回のリリースでは、フロントエンドのHTTPサーバがバックエンドとして
複数のDroonga Engineノードに接続できるようになりました。
クラスタ内のEngineノードが停止した場合でも、残ったEngineノードに
接続する形で動作し続けます。

```

### [ ] Twitter

https://twitter.com/groonga

```text
Droonga 1.0.8 is out! Droonga is a distributed, scalable data processing engine. http://droonga.org/news/2014/11/29/release.html
```

```text
Droonga 1.0.8をリリースしました！ 分散型のスケーラブルなデータ処理エンジンであるDroongaの最新情報は、こちらをご覧下さい： http://droonga.org/news/2014/11/29/release.ja.html
```
