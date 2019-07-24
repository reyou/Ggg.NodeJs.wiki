### express 
```
process.env.DEBUG = "express:*";
const express = require("express");
```
### additional info that we might need

1. Timestamp - to know when things happened
1. Computer/Server Name - in case you are running a distributed system
1. Process ID - in case you are running multiple Node processes using something like pm2
1. Message - an actual message with some content
1. Stack Trace - in case we are logging an error
1. Maybe some additional variables/info

### intro
In a nutshell, this allows us to use the redirect (>) and pipe (|) operators to work with error and diagnostic information separate from the actual outcome of an application. While > allows us to **redirect the output** of a command into a file, 2> allows us to redirect the output of **stderr** into a file. For example, this command would pipe "Hello there"  into a file called hello.log and "Bye bye" into a file called error.log.

```
console.log('Hello there');
console.error('Bye bye');
```
```
$ node index.js > hello.log 2> error.log
```