## Confirm Droonga works well

* [x] Run [initial tutorial](http://droonga.org/tutorial/1.1.0/groonga/) with droonga-engine and express-droonga on master and confirm they return the expected result.
* [x] Run [dump-restore tutorial](http://droonga.org/tutorial/1.1.0/dump-restore/).
* [x] Run [add-replica tutorial](http://droonga.org/tutorial/1.1.0/add-replica/).
* [ ] Run [plugin development tutorial of adapter](http://droonga.org/tutorial/1.1.0/plugin-development/adapter/). (not needed)
* [ ] Run [plugin development tutorial of handler](http://droonga.org/tutorial/1.1.0/plugin-development/handler/). (not needed)

## Publish packages

Gem

* [x] droonga-engine http://rubygems.org/gems/droonga-engine
* [x] droonga-client http://rubygems.org/gems/droonga-client
* [x] drntest http://rubygems.org/gems/drntest
* [x] drndump http://rubygems.org/gems/drndump
* [ ] droonga-message-pack-packer-ruby http://rubygems.org/gems/droonga-message-pack-packer (not needed)
* [ ] grn2drn http://rubygems.org/gems/grn2drn (not needed)
* [ ] drnbench http://rubygems.org/gems/drnbench (not needed)

Npm

* [x] droonga-http-server https://npmjs.org/package/droonga-http-server
* [x] express-droonga https://npmjs.org/package/express-droonga

## Announce

### [x] droonga.org

Update list of releases for tutorials and reference also!

 * http://droonga.org/news/2015/04/29/release.ja.html
 * http://droonga.org/news/2015/04/29/release.html

### [x] groonga-talk

groonga-talk@lists.sourceforge.net

http://sourceforge.net/mailarchive/forum.php?forum_name=groonga-talk

```text
Subject: [ANN] Droonga 1.1.0


Hi,

Droonga project has been released Droonga 1.1.0:
  http://droonga.org/news/2015/04/29/release.html

What's Droonga?
-------------

Droonga is a distributed full text search engine, compatible
to Groonga. A Droonga cluster works like an HTTP server
compatible to Groonga with the replication feature.

About this release
------------------

The most important topic on this release is
*true hot-add of replica nodes*. It was one of long-planned
features of Droonga, but we've got it. Now you can add new
replica nodes to your Droonga cluster without any downtime,
even if you don't stop crawling/adding new data!
For more details, see the release entry:
  http://droonga.org/news/2015/04/29/release.html
```

### [x] groonga-dev

groonga-dev@lists.sourceforge.jp

http://sourceforge.jp/projects/groonga/lists/archive/dev/

```text
Subject: [ANN] Droonga 1.1.0

Droonga開発チームの結城です。

本日、Droonga 1.1.0をリリースしました！

リリースアナウンスのエントリー:
  http://droonga.org/news/2015/04/29/release.ja.html

今回のリリースにおける最大の改善点は、*replicaノードの完全な
Hot-Addへの対応*です。
この機能はDroongaに必要な基本機能の1つとして長らく認識されて
いましたが、ようやく実現の運びとなりました。Droongaクラスタは、
ダウンタイム無しでreplicaノードを追加できるようになりました。
クローリングや新規データの追加を停止する必要はもうありません！
詳細は上記のリリースアナウンスをご参照下さい。

Droongaは今後もさらに実装とドキュメントの整備を進め、完成度や実用性を
高めていく予定です。これからのDroongaにも、どうぞご期待下さい！
```

### [x] blogroonga (en)

http://groonga.org/blog/

```text
---
layout: post.en
title: Droonga 1.1.0 has been released
description: Droonga 1.1.0 has been released
---

## Droonga 1.1.0 has been released

Today we've released [Droonga 1.1.0](http://droonga.org/news/2015/04/29/release.html).

Droonga is a distributed full text search engine, compatible to Groonga.
The name is originated from "Distributed Groonga".

The most important topic on this release is *true hot-add of replica nodes*.
It was one of long-planned features of Droonga, but we've got it.
Now you can add new replica nodes to your Droonga cluster without any downtime, even if you don't stop crawling/adding new data!

Now Droonga is under development continuously.
Please try Droonga and join us to accelerate the development!
```

### [x] blogroonga (ja)

http://groonga.org/ja/blog/

```text
---
layout: post.ja
title: Droonga 1.1.0 をリリースしました
description: Droonga 1.1.0 をリリースしました
---

## Droonga 1.1.0 をリリースしました

[Droonga 1.1.0](http://droonga.org/news/2015/04/29/release.ja.html)をリリースしました！

Droongaは、Groongaと互換性がある分散型の全文検索システムです。
「Distributed Groonga」に由来するその名が示す通り、DroongaはGroongaをベースに構築されています。

今回のリリースにおける最大の改善点は、*replicaノードの完全なHot-Addへの対応*です。
この機能はDroongaに必要な基本機能の1つとして長らく認識されていましたが、ようやく実現の運びとなりました。
Droongaクラスタは、ダウンタイム無しでreplicaノードを追加できるようになりました。
クローリングや新規データの追加を停止する必要はもうありません！

Droonga は現在も継続的に開発が行われております。
興味を持たれた方は、試しに使ってみたり、ぜひ開発に参加してください！
```

### [x] facebook

https://www.facebook.com/groonga

Share droonga.org entry with attractive message:

```
Droonga 1.1.0 has been released!

Droonga is a scalable data processing engine, based on a stream oriented processing model. The name is originated from "Distributed Groonga".

On this release, true hot-add of replica nodes is available.
Now you can add new replica nodes to your Droonga cluster without any downtime.

http://droonga.org/news/2015/04/29/release.html
```


```
Droonga 1.1.0 をリリースしました!

Droongaは、Groongaと互換性がある分散型の全文検索システムです。
「Distributed Groonga」に由来するその名が示す通り、DroongaはGroongaをベースに構築されています。

今回のリリースでは、replicaノードの完全なHot-Addに対応しました。
ダウンタイム無しでreplicaノードを追加できます。
クローリングや新規データの追加を停止する必要はもうありません！

http://droonga.org/news/2015/04/29/release.ja.html
```

### [x] Twitter

https://twitter.com/groonga

```text
Droonga 1.1.0 is out!
Droonga is a distributed, scalable data processing engine.
http://droonga.org/news/2015/04/29/release.html
```

```text
Droonga 1.1.0をリリースしました！
分散型のスケーラブルなデータ処理エンジンであるDroongaの最新情報は、こちらをご覧下さい：
http://droonga.org/news/2015/04/29/release.ja.html
```
