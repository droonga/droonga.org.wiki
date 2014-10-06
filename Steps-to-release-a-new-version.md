## Confirm that the tutorial is available.

Try the [tutorial](http://droonga.org/tutorial/) ([Japanese](http://droonga.org/ja/tutorial/)
) and confirm that it works correctly. Otherwise, stop the release process and fix issues.

[[Setup testing environment]] at first.

Notes:

 * Delete service users before installation.
   1. `# userdel -r droonga-engine`
   2. `# rm -rf /home/droonga-engine`
   3. `# userdel -r droonga-http-server`
   4. `# rm -rf /home/droonga-http-server`
 * Install droonga-engine from the master/HEAD, not rubygems. Steps:
   1. Install required packages. `sudo apt-get install git; sudo gem1.9.1 install bundler --no-ri --no-rdoc`
   2. Clone droonga-engine#master. `git clone https://github.com/droonga/droonga-engine.git`
   3. `cd` to the repository. `cd droonga-engine`
   4. Run `bundle install` or `bundle update`
   5. Install official "rroonga" `sudo gem1.9.1 install rroonga --no-ri --no-rdoc`
   6. Create gem package by `bundle exec rake build`
   7. Install the built gem file by `sudo gem1.9.1 install "pkg/*.gem" --no-ri --no-rdoc`
 * Install droonga-http-server from the master/HEAD, not npmjsorg. Steps:
   1. Clone droonga-http-server#master. `git clone https://github.com/droonga/droonga-http-server.git`
   2. `cd` to the repository. `cd droonga-http-server`
   3. Modify the source of the express-droonga, like:
      
            "dependencies": {
              "express": "*",
              "express-droonga": "git://github.com/droonga/express-droonga.git#master"
            }
   4. Install dependencies by `sudo npm install -g`
 * Install drndump from the master/HEAD, not rubygems. Steps:
   1. Clone drndump#master. `git clone https://github.com/droonga/drndump.git`
   2. `cd` to the repository. `cd drndump`
   3. Create gem package by `bundle exec rake build`
   4. Install the built gem file by `sudo gem1.9.1 install "pkg/*.gem" --no-ri --no-rdoc`
 * Install drnbench from the master/HEAD, not rubygems. Steps:
   1. Clone drnbench#master. `git clone https://github.com/droonga/drnbench.git`
   2. `cd` to the repository. `cd drnbench`
   3. Create gem package by `bundle exec rake build`
   4. Install the built gem file by `sudo gem1.9.1 install "pkg/*.gem" --no-ri --no-rdoc`

## Write checklist

See [[Release Checklist for 1.0.3]] as an example.

## Create tags and publish package

#### Gem packages

```
$ rake release
```

The command creates a tag and publish the package to the rubygems.org automatically. Then, make sure that the latest release is correctly published to the rubygems.org.

 * [droonga-client](http://rubygems.org/gems/droonga-client)
 * [droonga-engine](http://rubygems.org/gems/droonga-engine)
 * [droonga-message-pack-packer](http://rubygems.org/gems/droonga-message-pack-packer)
 * [drnbench](http://rubygems.org/gems/drnbench)
 * [drndump](http://rubygems.org/gems/drndump)
 * [drntest](http://rubygems.org/gems/drntest)
 * [grn2drn](http://rubygems.org/gems/grn2drn)

Then make sure that the latest release is actually installable.

```
$ gem install droonga-engine
```

After all you should bump the version embedded in the "droonga-engine.gemspec" for the next release.


#### Npm packages

At first, if you've never released any package to the npmjs.org, then you have to register yourself. Run a command "npm adduser" and register yourself, with a lately version of the npm. (It will fail if you are trying to do it with an old version like 0.6.x which is installed by "apt".)

```
$ git tag -a v0.8.0
$ git push --tags
$ npm publish
```

Then, make sure that the latest release is correctly published to the npmjs.org via project pages or [Recently Updated list in the home](https://npmjs.org/).

 * [express-droonga](https://npmjs.org/package/express-droonga)
 * [droonga-http-server](https://npmjs.org/package/droonga-http-server)

Then make sure that the latest release is actually installable.

```
$ npm install express-droonga
$ npm install droonga-http-server
```

After all you should bump the version embedded in the "package.json" for the next release.

## Update droonga.org

Update them:

 * _config.yml (current version)
 * news/_posts/xxxx-xx-xx-release.md (publish it)
 * reference/index.md (current, next, and list of old versions)
 * tutorial/index.md (current, next, and list of old versions)

Copy reference and tutorial for the next version.

Note, *"current_version" means the version we are going to release, not the version for the next month*.

    $ current_version=1.0.3
    $ next_version=1.0.4
    $ targets="reference tutorial"
    $ for target in $targets; do \
        rm -r $target/$next_version; \
        cp -r $target/$current_version $target/$next_version; \
        find $target -name "*~" | xargs rm; \
      done
    $ bundle exec rake
    $ grep -r -E "\{\{ *site\.droonga_version *\}\}" $targets _po ja | \
        cut -d ":" -f 1 | sort | uniq | grep $current_version | \
        xargs sed -i -r -e "s/\{\{ *site\.droonga_version *\}\}/$current_version/g"
    $ for target in $targets; do \
        git add $target/$next_version;
      done
    $ find _po -name "*.po" | grep -v -E "(\.edit|\.pot|vendor|~)" | grep $next_version | xargs git add
    $ find ja -name "*.md" | grep $next_version | xargs git add
    $ git commit -m "Add API documents for the next version $next_version"
    $ git status | grep modified: | grep $current_version | cut -d ":" -f 2 | xargs git add
    $ git commit -m "Substantiate version number in old documents for $current_version"

## Announce the release

 * groonga-talk mailing list: groonga-talk@lists.sourceforge.net
 * groonga-dev mailing list: groonga-dev@lists.sourceforge.jp
 * blogroonga:
   * https://github.com/groonga/groonga.org/tree/gh-pages/en/_posts
   * https://github.com/groonga/groonga.org/tree/gh-pages/ja/_posts
 * Twitter https://twitter.com/groonga
 * Facebook https://www.facebook.com/groonga
