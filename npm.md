### Title:	npm tricks part 1: Get list of globally installed packages
  * Url:	https://medium.com/@alberto.schiabel/npm-tricks-part-1-get-list-of-globally-installed-packages-39a240347ef0
```
$ npm list -g --depth 0
```

### Update NPM itself
```
$ npm -v
$ npm install -g npm
```

### NPM’s config file, .npmrc
* https://c2fo.io/node/npm/javascript/2016/06/03/protecting-your-product-with-npm-save-exact/

NPM comes with a built-in, inheritance based configuration system. This system is broken up into four files.

1. per-project config file - /path/to/my/project/.npmrc
1. per-user config file - ~/.npmrc
1. global config file - $PREFIX/etc/npmrc
1. npm builtin config file - /path/to/npm/npmrc


### node.js - What's the difference between tilde(~) and caret(^) in package.json? - Stack Overflow
Url:	https://stackoverflow.com/questions/22343224/whats-the-difference-between-tilde-and-caret-in-package-json

**The tilde ~ matches the most recent patch version** (the third number) for the specified minor version (the second number).
~1.2.3 will match all 1.2.x versions but will hold off on 1.3.0.

**The caret ^ is more relaxed**. It matches the most recent minor version (the second number) for the specified major version (the first number).
^1.2.3 will match any 1.x.x release including 1.3.0, but will hold off on 2.0.0.




### Permission Denied (publickey)
https://gist.github.com/reyou/4c70443bb0be6537547da877e83f5a7d

![](https://res.cloudinary.com/foodception/image/upload/v1536347519/Ggg.Github/Ggg.NodeJs/npm.png)

***

### $ npm
```
Usage: npm <command>

where <command> is one of:
    access, adduser, audit, bin, bugs, c, cache, ci, cit,
    clean-install, clean-install-test, completion, config,
    create, ddp, dedupe, deprecate, dist-tag, docs, doctor,
    edit, explore, fund, get, help, help-search, hook, i, init,
    install, install-ci-test, install-test, it, link, list, ln,
    login, logout, ls, org, outdated, owner, pack, ping, prefix,
    profile, prune, publish, rb, rebuild, repo, restart, root,
    run, run-script, s, se, search, set, shrinkwrap, star,
    stars, start, stop, t, team, test, token, tst, un,
    uninstall, unpublish, unstar, up, update, v, version, view,
    whoami

npm <command> -h  quick help on <command>
npm -l            display full usage info
npm help <term>   search for help on <term>
npm help npm      involved overview

Specify configs in the ini-formatted file:
    C:\Users\qqq\.npmrc
or on the command line via: npm <command> --key value
Config info can be viewed via: npm help config

npm@6.13.1 C:\Users\qqq\AppData\Roaming\npm\node_modules\npm
```