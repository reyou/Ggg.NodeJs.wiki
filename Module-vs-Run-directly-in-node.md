[How to check whether a script is running under node.js?](https://stackoverflow.com/questions/4224606/how-to-check-whether-a-script-is-running-under-node-js)  
https://stackoverflow.com/a/8388974/929902

Related: to check whether it has been required as a module vs run directly in node, you can check 
```
if (require.main === module) {
 // I am called directly via debugger (like F5)
 // run test code here
}
else {
 // I am referenced as module.
}
```
http://nodejs.org/docs/latest/api/modules.html#accessing_the_main_module

