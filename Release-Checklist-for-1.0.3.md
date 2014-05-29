## Confirm Droonga works well

* [x] Run [initial tutorial](http://droonga.org/tutorial/1.0.3/groonga/) with droonga-engine and express-droonga on master and confirm they return the expected result.
* [x] Run [dump-restore tutorial](http://droonga.org/tutorial/1.0.3/dump-restore/).
* [x] Run [add-replica tutorial](http://droonga.org/tutorial/1.0.3/add-replica/).
* [ ] Run [plugin development tutorial of adapter](http://droonga.org/tutorial/1.0.3/plugin-development/adapter/). (not needed)
* [ ] Run [plugin development tutorial of handler](http://droonga.org/tutorial/1.0.3/plugin-development/handler/). (not needed)

## Publish packages

Gem

* [x] droonga-engine http://rubygems.org/gems/droonga-engine
* [x] droonga-client http://rubygems.org/gems/droonga-client
* [x] drntest http://rubygems.org/gems/drntest
* [x] drndump http://rubygems.org/gems/drndump
* [x] droonga-message-pack-packer-ruby http://rubygems.org/gems/droonga-message-pack-packer
* [ ] grn2drn http://rubygems.org/gems/grn2drn (not needed)
* [ ] drnbench http://rubygems.org/gems/drnbench (not needed)

Npm

* [x] droonga-http-server https://npmjs.org/package/droonga-http-server
* [x] express-droonga https://npmjs.org/package/express-droonga

## Announce

### [x] droonga.org

Update list of releases for tutorials and reference also!

http://droonga.org/news/2014/05/29/release.html

### [x] groonga-talk

groonga-talk@lists.sourceforge.net

http://sourceforge.net/mailarchive/forum.php?forum_name=groonga-talk

```text
Subject: [ANN] Droonga 1.0.3


Hi,

Droonga project has been released Droonga 1.0.3:
  http://droonga.org/news/2014/05/29/release.html

About Droonga
-------------

Droonga is a distributed full text search engine, compatible to Groonga.

It is designed as a scalable data processing engine, based on a stream
oriented processing model. In many operations (searching, updating,
grouping, and so on), Droonga processes various data by pipeline.
As the result, Droonga has large potential around its flexibility
and extensibility. Moreover, those features provide high availability
for people who develop any data processing engine based on Droonga.
You can process complex operations by mixing operations, and you can
add custom operations to Droonga via plugins written as Ruby-scripts.

About this release
------------------

The most important topic on this release is that there are many
improvements to use a Droonga cluster as a stable service. Now Droonga
nodes observe each other and keep the cluster working even if one of
replicas is dead. And you can add new replicas, remove existing replicas,
and replace replicas with new one, without stopping of the cluster
(only for "read-only" requests).

For more details, see new tutorials and the release entry:
  http://droonga.org/tutorial/1.0.3/dump-restore/
  http://droonga.org/tutorial/1.0.3/add-replica/
  http://droonga.org/news/2014/05/29/release.html
```

### [x] groonga-dev

groonga-dev@lists.sourceforge.jp

http://sourceforge.jp/projects/groonga/lists/archive/dev/

```text
Subject: [ANN] Droonga 1.0.3

結城です。

本日、Droonga 1.0.3をリリースしました！
リリースアナウンスのエントリー:
  http://droonga.org/news/2014/05/29/release.html

今回のリリースでの注目点は、クラスタを安定して運用できるように
するための様々な改善です。
今バージョンから、ノード同士が互いの死活監視を行い、1つあるいは
複数のノードが動作を停止してもクラスタ全体としては動作を継続
できるようになりました。
また、既存クラスタへのノードの追加、削除、差し替えの手順が確立
されました。書き込みを停止しなくてはならないなど、作業中の
サービスレベルを低下させる必要はあるものの、クラスタの動作を
停止させることなくノード構成を変更することができます。
詳しくは以下の新しいチュートリアルを参照して下さい。

  http://droonga.org/ja/tutorial/1.0.3/dump-restore/
  http://droonga.org/ja/tutorial/1.0.3/add-replica/

Droongaは今後もさらに実装とドキュメントの整備を進め、完成度や実用性を
高めていく予定です。これからのDroongaにも、どうぞご期待下さい！
```

### [x] blogroonga (en)

http://groonga.org/blog/

```textile
---
layout: post.en
title: Droonga 1.0.3 has been released
---

h2. Droonga 1.0.3 has been released

Today we've released "Droonga 1.0.3":http://droonga.org/news/2014/05/29/release.html .

Droonga is a distributed full text search engine, compatible to Groonga. The name is originated from "Distributed Groonga".

You can replace nodes in your cluster without stopping of the service. See new tutorials: "how to dump and restore":http://droonga.org/tutorial/1.0.3/dump-restore/ and "how to modify replicas":http://droonga.org/tutorial/1.0.3/add-replica/ .

Now Droonga is under active development. Please try Droonga and join us to accelerate the development!
```

### [x] blogroonga (ja)

http://groonga.org/ja/blog/

```textile
---
layout: post.ja
title: Droonga 1.0.3 をリリースしました
---

h2. Droonga 1.0.3 をリリースしました

"Droonga 1.0.3":http://droonga.org/news/2014/05/29/release.html をリリースしました！

Droongaは、Groongaと互換性がある分散型の全文検索システムです。
「Distributed Groonga」に由来するその名が示す通り、DroongaはGroongaをベースに構築されています。

今回のリリースでは、サービスを停止させることなくクラスタのノード構成を変更できるようになりました。詳しくは、 "ダンプとリストアの手順":http://droonga.org/ja/tutorial/1.0.3/dump-restore/ と "replicaの構成の変更手順":http://droonga.org/ja/tutorial/1.0.3/add-replica/ の2つの新しいチュートリアルを参照してください。

Droonga は現在活発に開発が行われております。
興味を持たれた方は、試しに使ってみたり、ぜひ開発に参加してください！
```

### [x] facebook

https://www.facebook.com/groonga

Share droonga.org entry with attractive message:

```
Droonga 1.0.3 has been released! This is our first major release.

Droonga is a scalable data processing engine, based on a stream oriented processing model. The name is originated from "Distributed Groonga".

Now you can replace nodes in your cluster without stopping of the service. See new tutorials.

http://droonga.org/tutorial/1.0.3/dump-restore/ 
http://droonga.org/tutorial/1.0.3/add-replica/
```

### [x] Twitter

https://twitter.com/groonga

```text
Droonga 1.0.3 is out! Droonga is a scalable data processing engine. http://droonga.org/news/2014/05/29/release.html
```
