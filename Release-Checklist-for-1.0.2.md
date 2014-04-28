## Confirm Droonga works well

* [ ] Run [basic tutorial](http://droonga.org/tutorial/basic/) with droonga-engine and express-droonga on master and confirm they return the expected result.
* [ ] Run [Groonga tutorial](http://droonga.org/tutorial/groonga/) with droonga-engine and express-droonga on master and confirm they return the expected result.
* [ ] Run [plugin development tutorial of adapter](http://droonga.org/tutorial/plugin-development/adapter/).
* [ ] Run [plugin development tutorial of handler](http://droonga.org/tutorial/plugin-development/handler/).

## Publish packages

* [ ] droonga-engine http://rubygems.org/gems/droonga-engine
* [ ] express-droonga https://npmjs.org/package/express-droonga
* [ ] droonga-http-server https://npmjs.org/package/droonga-http-server
* [ ] droonga-client http://rubygems.org/gems/droonga-client
* [ ] drntest http://rubygems.org/gems/drntest
* [ ] grn2drn http://rubygems.org/gems/grn2drn (not needed)
* [ ] drnbench http://rubygems.org/gems/drnbench (not needed)

## Announce

### [ ] droonga.org

http://droonga.org/news/2014/04/29/release.html

### [ ] groonga-talk

groonga-talk@lists.sourceforge.net

http://sourceforge.net/mailarchive/forum.php?forum_name=groonga-talk

```text
Subject: [ANN] Droonga 1.0.2


Hi,

Droonga project has been released Droonga 1.0.2:
  http://droonga.org/news/2014/04/29/release.html

About Droonga
-------------

Droonga is a scalable data processing engine, based on a stream oriented
processing model. In many operations (searching, updating, grouping, and
so on), Droonga processes various data by pipeline. As the result,
Droonga has large potential around its flexibility and extensibility.
Moreover, those features provide high availability for people who
develop any data processing engine based on Droonga. You can process
complex operations by mixing operations, and you can add custom
operations to Droonga via plugins written as Ruby-scripts.

About this release
------------------

There are two large topics on the release 1.0.2.

The most important topic on this release is that the core component
aka Droonga Engine becomes Fluentd-free. As the result, the project
(and the Gem package) "fluent-plugin-droonga" is renamed to
"droonga-engine". Of course the compatibility of the protocol is still
there.

And, now Droonga has better compatibility to Groonga. Moreover there
is a new tutorial for Groonga users aiming to migrate from Groonga to
Droonga. Droonga is still under development, but it already can work
as a Groonga with the replication feature. Feel free to try it on!

http://droonga.org/tutorial/groonga/

For more details, see the release entry:
  http://droonga.org/news/2014/04/29/release.html
```

### [ ] groonga-dev

groonga-dev@lists.sourceforge.jp

http://sourceforge.jp/projects/groonga/lists/archive/dev/

```text
Subject: [ANN] Droonga 1.0.2

結城です。

本日、Droonga 1.0.2をリリースしました！
リリースアナウンスのエントリー: http://droonga.org/news/2014/04/29/release.html

今回のリリースでは2つの大きなトピックがあります。

まず1点目として、Droonga Engineの実装がFluentdに依存しなくなりました。
このため、Gemパッケージの名前が「fluent-plugin-droonga」から
「droonga-engine」へと変わりました。
（通信プロトコルとしては今まで通りfluentプロトコルを使用します。）

2点目として、GroongaのHTTPサーバとの互換性が向上しました。
今回のリリースではセットアップの手順が簡素化されてきたのに加えて、
Groonga互換機能の拡充により、すでにGroongaをお使いの方には
Groonga HTTPサーバと同じ感覚でお使いいただけるようになってきています。
Groongaユーザ向けのチュートリアルも新たに用意しましたので、
ぜひ一度お試しください。

http://droonga.org/tutorial/groonga/

Droongaは今後もさらに実装とドキュメントの整備を進め、完成度や実用性を
高めていく予定です。これからのDroongaにも、どうぞご期待下さい！
```

### [ ] blogroonga (en)

http://groonga.org/blog/

```textile
---
layout: post.en
title: Droonga 1.0.2 has been released
---

h2. Droonga 1.0.2 has been released

Today we've released "Droonga 1.0.2":http://droonga.org/news/2014/04/29/release.html .

Droonga is a scalable data processing engine, based on a stream oriented processing model. The name is originated from "Distributed Groonga". Yes, it is built on top of Groonga. In many operations (searching, updating, grouping, and so on), Droonga processes various data by pipeline. As the result, Droonga has large potential around its flexibility and extensibility. Moreover, those features provide high availability for people who develop any data processing engine based on Droonga. You can process complex operations by mixing operations, and you can add custom operations to Droonga via plugins written as Ruby-scripts.

Now Droonga is under active development. Please try Droonga and join us to accelerate the development!
```

### [ ] blogroonga (ja)

http://groonga.org/ja/blog/

```textile
---
layout: post.ja
title: Droonga 1.0.2 をリリースしました
---

h2. Droonga 1.0.2 をリリースしました

"Droonga 1.0.2":http://droonga.org/news/2014/04/29/release.html をリリースしました！

Droongaは、ストリーム指向の処理モデルを採用したスケーラブルなデータ処理エンジンです。
「Distributed Groonga」に由来するその名が示す通り、DroongaはGroongaをベースに構築されています。
検索、更新、集約などの多くの操作がパイプラインを通じて行われるこのモデルにより、
Droongaは高い柔軟性と拡張性を備えています。
また、既存操作の組み合わせによる複雑な操作にも対応しています。
ユーザーはRubyでプラグインを開発して、独自の操作をDroongaに加える事ができます。

Droonga は現在活発に開発が行われております。
興味を持たれた方は、試しに使ってみたり、ぜひ開発に参加してください！
```

### [ ] facebook

https://www.facebook.com/groonga

Share droonga.org entry with attractive message:

```
Droonga 1.0.2 has been released! This is our first major release.

Droonga is a scalable data processing engine, based on a stream oriented processing model. The name is originated from "Distributed Groonga". Yes, it is built on top of Groonga. In many operations (searching, updating, grouping, and so on), Droonga processes various data by pipeline. As the result, Droonga has large potential around its flexibility and extensibility. Moreover, those features provide high availability for people who develop any data processing engine based on Droonga. You can process complex operations by mixing operations, and you can add custom operations to Droonga via plugins written as Ruby-scripts.
```

### [ ] Twitter

https://twitter.com/groonga

```text
Droonga 1.0.2 is out! Droonga is a scalable data processing engine. http://droonga.org/news/2014/04/29/release.html
```
