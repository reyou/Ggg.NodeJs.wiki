CommonJS is a project with the goal of specifying an ecosystem for JavaScript outside the browser (for example, on the server or for native desktop applications). In May 2013, Isaac Z. Schlueter, the author of npm, the package manager for Node.js, said **CommonJS is being made obsolete by Node.js**, and is avoided by the core Node.js developers. 
https://en.wikipedia.org/wiki/CommonJS


CommonJS defines a module format. Unfortunately, it was defined without giving browsers equal footing to other JavaScript environments. Because of that, there are CommonJS spec proposals for Transport formats and an asynchronous require. http://requirejs.org/docs/commonjs.html

How the module system, CommonJS & require works
https://blog.risingstack.com/node-js-at-scale-module-system-commonjs-require/

```
// add.js
function add (a, b) {
  return a + b
}

module.exports = add
```

```
// index.js
const add = require('./add')

console.log(add(4, 5))
//9
```


https://medium.com/computed-comparisons/commonjs-vs-amd-vs-requirejs-vs-es6-modules-2e814b114a0b

**require** is a function used to import functions from another module. 
**exports** is an object where any function put into it will get exported.

```
//------ payments.js ------
var customerStore = require('store/customer'); // import module
//------ store/customer.js ------
exports = function(){
    return customers.get('store);
}
```