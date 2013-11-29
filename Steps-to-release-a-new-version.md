## Write checklist

See [[Release Checklist for 0.7.0]] as an example.

## Create tags and publish package.

#### fluent-plugin-droonga

```
$ make release
```

The command creates a tag and publish the package to the rubygems.org automatically.

After all you should bump the version embedded in the "fluent-plugin-droonga.gemspec" for the next release.


#### express-droonga

```
$ git tag -a v0.8.0
$ git push --tags
$ npm publish
```

After all you should bump the version embedded in the "package.json" for the next release.
