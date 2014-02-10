## Confirm Droonga works well

* [x(on 2014-02-07)] Run [basic tutorial](http://droonga.org/tutorial/basic/) with f-p-d and express-droonga on master and confirm they return the expected result.
* [x(on 2014-02-07)] Run [plugin development tutorial](http://droonga.org/tutorial/plugin-development/adapter/). (0.9.9 only)

## Publish packages

* [x] fluent-plugin-droonga http://rubygems.org/gems/fluent-plugin-droonga
* [x] express-droonga https://npmjs.org/package/express-droonga
* [x] droonga-client http://rubygems.org/gems/droonga-client
* [x(not needed)] drntest http://rubygems.org/gems/drntest
* [x(not needed)] drnbench http://rubygems.org/gems/drnbench

## Announce

### [x] droonga.org

http://droonga.org/news/2014/02/09/release.html

### [X] groonga-talk

groonga-talk@lists.sourceforge.net

http://sourceforge.net/mailarchive/forum.php?forum_name=groonga-talk

```text
Subject: [ANN] Droonga 0.9.9


Hi,

Droonga project has been released Droonga 0.9.9:
  http://droonga.org/news/2014/02/09/release.html

We have decided to postpone 1.0.0 release.
Because we need some work to stabilize APIs of plugin, which must be done for 1.0.0.
1.0.0 will be released at 28 February.
Instead, we have released 0.9.9.

About Droonga
-------------

Droonga is a scalable data processing engine, based on a stream oriented
processing model. The name is originated from "Distributed Groonga". In
many operations (searching, updating, grouping, and so on), Droonga
processes various data by pipeline. As the result, Droonga has large
potential around its flexibility and extensibility.
Moreover, those features provide high availability for people who
develop any data processing engine based on Droonga. You can process
complex operations by mixing operations, and you can add custom
operations to Droonga via plugins written as Ruby-scripts.


About this release
------------------

The release 0.9.9 has the following improvements:

  * search: Supported "attributes" for elements of output.
  * APIs for Adapter plugins are stabilized.
    * Now you can develop any Droonga plugin which translates request
      and response messages, between the Droonga Engine and the client
      including the Protocol Adapter. See the plugin development
      tutorial for more details.
      http://droonga.org/tutorial/plugin-development/
    * Other type plugins will become developable in near future, so
      please wait for the next release...
 * The built-in REST interface of the express-droonga generates
   queries more intelligently. For example, the search query for
   the URL "http://localhost:3000/droonga/tables/Store" will be
   named as "stores" from the table name automatically. 
```

### [x] groonga-dev

groonga-dev@lists.sourceforge.jp

http://sourceforge.jp/projects/groonga/lists/archive/dev/

Sorry... I didn't use the content...

```text
Subject: [ANN] Droonga 0.9.9

須藤です。

今日は年に一度の月初の肉の日ですね！
Droonga 0.9.9をリリースしました！

リリースアナウンスのエントリー: http://droonga.org/news/2014/02/09/release.html

今日は本来はDroonga 1.0.0のリリースを予定していたのですが、本体の拡張性を
維持しつつ皆さんに安心して気軽にプラグインを開発していただけるように
するためには、まだAPIの見直しが必要であるとの結論に達したため、1.0.0の
リリースを延期して代わりに0.9.9としました。

その代わりといっては何ですが、Droonga Engineとクライアント（Protocol
Adapterも含む）の間でリクエストとレスポンスのメッセージを変換する
Adapterというプラグインについてのみ、開発を行えるように先行してAPIと
ドキュメントを整備しました。
Droonga 0.9.9用に開発したAdapterプラグインはDroonga 1.0.0以降でも
変わらずに利用できる見込みですので、ぜひとも開発に挑戦してみてください！

初の正式版であるDroonga 1.0.0は、2月29日……ではなくて2月28日のリリースを
予定しています。1.0.0では他の種類のプラグインについてもAPIを整備し、
任意の処理を分散できるようになる予定です。乞う御期待！
```

### [x] blogroonga (en)

http://groonga.org/blog/

```textile
---
layout: post.en
title: Droonga 0.9.9 has been released
---

h2. Droonga 0.9.9 has been released

Today we've released "Droonga 0.9.9":http://droonga.org/news/2014/02/09/release.html .

Droonga is a scalable data processing engine, based on a stream oriented processing model. The name is originated from "Distributed Groonga". Yes, it is built on top of Groonga. In many operations (searching, updating, grouping, and so on), Droonga processes various data by pipeline. As the result, Droonga has large potential around its flexibility and extensibility. Moreover, those features provide high availability for people who develop any data processing engine based on Droonga. You can process complex operations by mixing operations, and you can add custom operations to Droonga via plugins written as Ruby-scripts.

Now Droonga is under active development. Please try Droonga and join us to accelerate the development!
```

### [x] blogroonga (ja)

http://groonga.org/ja/blog/

```textile
---
layout: post.ja
title: Droonga 0.9.9 をリリースしました
---

h2. Droonga 0.9.9 をリリースしました

"Droonga 0.9.9":http://droonga.org/news/2014/02/09/release.html をリリースしました！

Droongaは、ストリーム指向の処理モデルを採用したスケーラブルなデータ処理エンジンです。
「Distributed Groonga」に由来するその名が示す通り、DroongaはGroongaをベースに構築されています。
検索、更新、集約などの多くの操作がパイプラインを通じて行われるこのモデルにより、Droongaは高い柔軟性と拡張性を備えています。
また、既存操作の組み合わせによる複雑な操作にも対応しています。
ユーザーはRubyでプラグインを開発して、独自の操作をDroongaに加える事ができます。

Droonga は現在活発に開発が行われております。
興味を持たれた方は、試しに使ってみたり、ぜひ開発に参加してください！
```

### [x] facebook

https://www.facebook.com/groonga

Share droonga.org entry with attractive message:

```
Droonga 0.9.9 has been released!

Droonga is a scalable data processing engine, based on a stream oriented processing model. The name is originated from "Distributed Groonga". Yes, it is built on top of Groonga. In many operations (searching, updating, grouping, and so on), Droonga processes various data by pipeline. As the result, Droonga has large potential around its flexibility and extensibility. Moreover, those features provide high availability for people who develop any data processing engine based on Droonga. You can process complex operations by mixing operations, and you can add custom operations to Droonga via plugins written as Ruby-scripts.
```

### [x] Twitter

https://twitter.com/groonga

```text
Droonga 0.9.9 is out! Droonga is a scalable data processing engine. http://droonga.org/news/2014/02/09/release.html
```