## Confirm Droonga works well

* [ ] Run [initial tutorial](http://droonga.org/tutorial/1.0.6/groonga/) with droonga-engine and express-droonga on master and confirm they return the expected result.
* [ ] Run [dump-restore tutorial](http://droonga.org/tutorial/1.0.6/dump-restore/).
* [ ] Run [add-replica tutorial](http://droonga.org/tutorial/1.0.6/add-replica/).
* [ ] Run [plugin development tutorial of adapter](http://droonga.org/tutorial/1.0.6/plugin-development/adapter/). (not needed)
* [ ] Run [plugin development tutorial of handler](http://droonga.org/tutorial/1.0.6/plugin-development/handler/). (not needed)

## Publish packages

Gem

* [ ] droonga-engine http://rubygems.org/gems/droonga-engine
* [ ] droonga-client http://rubygems.org/gems/droonga-client
* [ ] drntest http://rubygems.org/gems/drntest (not needed)
* [ ] drndump http://rubygems.org/gems/drndump (not needed)
* [ ] droonga-message-pack-packer-ruby http://rubygems.org/gems/droonga-message-pack-packer (not needed)
* [ ] grn2drn http://rubygems.org/gems/grn2drn (not needed)
* [ ] drnbench http://rubygems.org/gems/drnbench

Npm

* [ ] droonga-http-server https://npmjs.org/package/droonga-http-server
* [ ] express-droonga https://npmjs.org/package/express-droonga (not needed)

## Announce

### [ ] droonga.org

Update list of releases for tutorials and reference also!

http://droonga.org/news/2014/09/29/release.html

### [ ] groonga-talk

groonga-talk@lists.sourceforge.net

http://sourceforge.net/mailarchive/forum.php?forum_name=groonga-talk

```text
Subject: [ANN] Droonga 1.0.6


Hi,

Droonga project has been released Droonga 1.0.6:
  http://droonga.org/news/2014/09/29/release.html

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

On this release, some stability issues are fixed.
Droonga becomes more safe, more usable.
For more details, see the release entry:
  http://droonga.org/news/2014/09/29/release.html
```

### [ ] groonga-dev

groonga-dev@lists.sourceforge.jp

http://sourceforge.jp/projects/groonga/lists/archive/dev/

```text
Subject: [ANN] Droonga 1.0.6

結城です。

本日、Droonga 1.0.6をリリースしました！
リリースアナウンスのエントリー:
  http://droonga.org/news/2014/09/29/release.html

今回のリリースでは、安定性に関わるいくつかの問題が修正されました。
そのため、より実運用に投入しやすくなってきています。

また、明日30日夜に、Droongaの現状の報告とヒアリングを兼ねたイベント
「Droonga Meetup」を開催します。
現在運用中のGroongaベースのWebアプリケーションをDroongaへ移行
される事を検討中の方や、Groongaの運用でレプリケーションの実現に
お悩みの方など、「Groonga」と「分散」という2つのキーワードに関心を
お持ちの方は、ぜひお越し下さい。

Droonga Meetup:
  http://groonga.doorkeeper.jp/events/13291

Droongaは今後もさらに実装とドキュメントの整備を進め、完成度や実用性を
高めていく予定です。これからのDroongaにも、どうぞご期待下さい！
```

### [ ] blogroonga (en)

http://groonga.org/blog/

```textile
---
layout: post.en
title: Droonga 1.0.6 has been released
---

h2. Droonga 1.0.6 has been released

Today we've released "Droonga 1.0.6":http://droonga.org/news/2014/09/29/release.html .

Droonga is a distributed full text search engine, compatible to Groonga. The name is originated from "Distributed Groonga".
On this release, some stability issues are fixed.
Droonga becomes more safe, more usable.

Now Droonga is under active development. Please try Droonga and join us to accelerate the development!
```

### [ ] blogroonga (ja)

http://groonga.org/ja/blog/

```textile
---
layout: post.ja
title: Droonga 1.0.6 をリリースしました
---

h2. Droonga 1.0.6 をリリースしました

"Droonga 1.0.6":http://droonga.org/news/2014/09/29/release.html をリリースしました！

Droongaは、Groongaと互換性がある分散型の全文検索システムです。
「Distributed Groonga」に由来するその名が示す通り、DroongaはGroongaをベースに構築されています。

今回のリリースでは、安定性に関わるいくつかの問題が修正されました。
そのため、より実運用に投入しやすくなってきています。

また、明日30日夜に、Droongaの現状の報告とヒアリングを兼ねたイベント「 "Droonga Meetup":http://groonga.doorkeeper.jp/events/13291 」を開催します。
現在運用中のGroongaベースのWebアプリケーションをDroongaへ移行される事を検討中の方や、Groongaの運用でレプリケーションの実現にお悩みの方など、「Groonga」と「分散」という2つのキーワードに関心をお持ちの方は、ぜひお越し下さい。

Droonga は現在活発に開発が行われております。
興味を持たれた方は、試しに使ってみたり、ぜひ開発に参加してください！
```

### [ ] facebook

https://www.facebook.com/groonga

Share droonga.org entry with attractive message:

```
Droonga 1.0.6 has been released!

Droonga is a scalable data processing engine, based on a stream oriented processing model. The name is originated from "Distributed Groonga".

On this release, some stability issues are fixed.
Droonga becomes more safe, more usable.
```

### [ ] Twitter

https://twitter.com/groonga

```text
Droonga 1.0.6 is out! Droonga is a scalable data processing engine. http://droonga.org/news/2014/09/29/release.html
```
