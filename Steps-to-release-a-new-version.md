## Write checklist

See [[Release Checklist for 0.7.0]] as an example.

## Create tags and publish package.

#### fluent-plugin-droonga

```
$ make release
```

The command creates a tag and publish the package to the rubygems.org automatically. Then, make sure that the latest release is correctly published to the rubygems.org via [fluent-plugin-droonga's page](http://rubygems.org/gems/fluent-plugin-droonga).

Then make sure that the latest release is actually installable.

```
$ gem install fluent-plugin-droonga
```

After all you should bump the version embedded in the "fluent-plugin-droonga.gemspec" for the next release.


#### express-droonga

```
$ git tag -a v0.8.0
$ git push --tags
$ npm publish
```

Then, make sure that the latest release is correctly published to the npmjs.org via [express-droonga's page](https://npmjs.org/package/express-droonga) or [Recently Updated list in the home](https://npmjs.org/).

Then make sure that the latest release is actually installable.

```
$ npm install express-droonga
```

After all you should bump the version embedded in the "package.json" for the next release.


