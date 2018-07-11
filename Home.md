### How to print a stack trace in Node.js?
https://stackoverflow.com/questions/2923858/how-to-print-a-stack-trace-in-node-js
```
console.log(new Error().stack);
console.trace();
```