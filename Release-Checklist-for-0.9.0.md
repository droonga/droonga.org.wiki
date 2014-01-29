## Confirm Droonga works well

* [X] Run [tutorial](http://droonga.org/tutorial/) with f-p-d and express-droonga on master and confirm they return the expected result.

## Publish packages

* [X] fluent-plugin-droonga http://rubygems.org/gems/fluent-plugin-droonga
* [X] express-droonga https://npmjs.org/package/express-droonga
* [X] droonga-client http://rubygems.org/gems/droonga-client
* [X] drntest http://rubygems.org/gems/drntest
* [X] drnbench http://rubygems.org/gems/drnbench

## Announce

### [X] droonga.org

http://droonga.org/news/2014/01/29/release.html

### [X] groonga-talk

groonga-talk@lists.sourceforge.net

http://sourceforge.net/mailarchive/forum.php?forum_name=groonga-talk

```text
Subject: [ANN] Droonga 0.9.0

Hi,

Droonga project has been released Droonga 0.9.0:
  http://droonga.org/news/2014/01/29/release.html

About Droonga
-------------

Droonga is a scalable data processing engine, built on top of Groonga.
It is based on a stream-oriented processing model, so it operates
data (for example, search, update, group, and so on) by pipeline.
The processing model makes Droonga flexible and extensible.
Droonga can also process complex operations by mixing operations.
Users can add custom operations to Droonga as Ruby plugins easily.

About this release
------------------

The release has the following improvements:

  * search: Supported "attributes" for elements of output.
  * table_remove: Implemented Groonga compatible
    table_remove command.
  * column_create: Implemented error handling.
  * catalog: Supported auto reloading.
  * Supported reducing responses from two or more nodes for
    Groonga compatible commands.
  * Supported three or more partitions.
  * Supported HTTP streaming.
  * droonga-client gem: droonga-client 0.1.1 has been
    released! droonga-client gem is a Ruby client library
    for Droonga.
  * drntest: Drntest 1.1.1 has been released! Drntest is a
    testing framework for Droonga.
  * drnbench: Drnbench 1.0.0 has been released! Drnbench is
    a benchmark tool for Droonga.
  * chef: Droonga related chef cookbooks are created. It is
    not well documented but works.
```

### [X] groonga-dev

groonga-dev@lists.sourceforge.jp

http://sourceforge.jp/projects/groonga/lists/archive/dev/

```text
Subject: [ANN] Droonga 0.9.0

須藤です。

今日は今年最初の肉の日ですね！
Droonga 0.9.0をリリースしました！

リリースアナウンスのエントリー: http://droonga.org/news/2014/01/29/release.html

なんと、今回のリリースでもプラグインを作れるくらいの情報を提
供できていません。。。おぉ。。。次回リリースこそは。。。！

他の方は以下のように実装が進んでいます。

  * searchコマンド: 値のメタ情報（名前とか型とか）の出力をサポート
  * Groonga互換: table_removeコマンドを追加
  * Groonga互換: column_createコマンドのエラー処理まわりを実装
  * Groonga互換: 複数ノードからのレスポンスをマージする機能を実装

  * catalog.jsonの自動リロード機能を追加。

  * 3パーティション以上の構成をサポート。

  * HTTPストリーミング機能を実装。

また、関連ツールも合わせてリリースしています。

  * droonga-client gem: RubyからDroongaに接続するライブラリー。
    droonga-client 0.1.1をリリース。
  * drntest: Droonga用のテスティングフレームワーク。
    Drntest 1.1.1をリリース。
  * drnbench: Droonga用のベンチマークツール。
    Drnbench 1.0.0をリリース。
  * chef: Droongaをデプロイするためのchefのレシピ。
    https://github.com/droonga/chef-cookbooks
    動くんですが、ドキュメントはありません。。。


↑からもうっすら感じると思いますが、chefで複数台構成の
Droongaシステムをデプロイしてベンチマークをとったりしながら開
発を進めています。分散することでパフォーマンスが向上すること
も確認しているので、今後のDroongaにもご期待下さい！
```

### [X] blogroonga (en)

http://groonga.org/blog/

```textile
---
layout: post.en
title: Droonga 0.9.0 has been released
---

h2. Droonga 0.9.0 has been released

Today we've released "Droonga 0.9.0":http://droonga.org/news/2014/01/29/release.html .

Droonga is a scalable data processing engine, built on top of Groonga. It is based on a stream-oriented processing model, so it operates data (for example, search, update, group, and so on) by pipeline. The processing model makes Droonga flexible and extensible. Droonga can also process complex operations by mixing operations. Users can add custom operations to Droonga as Ruby plugins easily.

Now Droonga is under active development. Please try Droonga and join us to accelerate the development!
```

### [X] blogroonga (ja)

http://groonga.org/ja/blog/

```textile
---
layout: post.ja
title: Droonga 0.9.0 をリリースしました
---

h2. Droonga 0.9.0 をリリースしました

"Droonga 0.9.0":http://droonga.org/news/2014/01/29/release.html をリリースしました！

Droongaは、ストリーム指向の処理モデルを採用したスケーラブルなデータ処理エンジンです。
検索、更新、集約などの多くの操作がパイプラインを通じて行われるこのモデルにより、Droongaは高い柔軟性と拡張性を備えています。
また、Droongaは既存操作の組み合わせによる複雑な操作にも対応しています。
ユーザーはRubyでプラグインを開発して、独自の操作をDroongaに加える事ができます。

Droonga は現在活発に開発が行われております。
興味を持たれた方は、試しに使ってみたり、ぜひ開発に参加してください！
```

### [X] facebook

https://www.facebook.com/groonga

Share droonga.org entry with attractive message:

```
Droonga 0.9.0 has been released!

Droonga is a scalable data processing engine. Droonga uses stream oriented processing model. Droonga processes data by pipeline. Many operations such as search, update, group are done in pipeline. The processing model provides flexibility and extensibility. Droonga can also process complex operations by mixing operations. Users can add custom operations to Droonga as Ruby plugins.
```

### [X] Twitter

https://twitter.com/groonga

```text
Droonga 0.9.0 is out! Droonga is a scalable data processing engine. http://droonga.org/news/2014/01/29/release.html
```