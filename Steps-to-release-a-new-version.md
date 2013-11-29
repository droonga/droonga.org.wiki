## Write checklist

See [[Release Checklist for 0.7.0]] as an example.

## Create tags

#### fluent-plugin-droonga

```
$ make release
```

After all you should bump the version embedded in the "fluent-plugin-droonga.gemspec" for the next release.


#### express-droonga

```
$ git tag -a v0.8.0
$ git push --tags
```

After all you should bump the version embedded in the "package.json" for the next release.
