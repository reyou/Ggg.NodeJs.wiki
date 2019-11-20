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

