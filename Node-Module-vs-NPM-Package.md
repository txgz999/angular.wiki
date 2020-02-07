##### Node Script
Create a Node script:
```javascript
-- test.js
console.log('Hello World');
```
then we can run this script in Node from cmd:
```cmd
node test.js
```

##### Node Module

Node module is similar to Javascript library.

Create a Node module:
``` javascript
-- my-module.js
exports.printMsg = function() {
    console.log('Hello World from a Node module');
}
```
Then a Node script can call the functions defined in this module as follows: create a javascript file in the same folder as my-module.js:
```javascript
-- my-test.js
var m = require('.\my-module.js');
m.printMsg();
```
then run from cmd:
```cmd
node my-test.js
```

##### node_modules

Notice although my-test.js and my-module.js are in the same folder, we cannot use the latter as follows:
```javascript
var m = require('my-module.js');
```
But if we create a sub-folder node_modules, and move my-module.js there, then the code above would work. Therefore node_modules is a magic place to hold node modules.

##### index.js
We can also create a sub-folder my-module under node_modules, can move my-module.js there and then rename it index.js, then we can run the my-test.js as well.

Notice that the my-module.js file is a Node module, the node_modules/my-module folder which contains index.js is also called a Node module.

A Node module contains functions exported through the `exports` object. This module can be imported in a script file through the `require` call and all the exported functions in the module then can be used in this script.

##### npm Package

The module we have created can be easily used by scripts and other modules we create, but how can we make it available to other people? npm provides a very convenient way called npm package. Let the folder my-module that contains an index.js file. Create a package.json file that contains a json object definition. We can create this file via running one of the following commands in cmd. The first one allows you to specify the json object values interactively. The second one provides default values:
* `npm init`
* `npm init -y`
Once we have this package.json file, this folder becomes a npm package, and can be published to the npm repository, a web site that hosts shared npm packages.

The json object defined in package.json contains the following attributes:
* name: that is the package name, need not be the same as the folder name, but have to be unique in the whole npm repository. There are some restriction to the name to be able to publish to the npm repository, include 1) all lower case letters, 2) cannot contains the word 'module'
* version: e.g. 1.0.0
* main: e.g. 'index.js'. Once we use npm package, we do not need to have the export function definition in index.js, it can be in any js file, just specify that in the main attribute

Once we have this repository ready, we can run `npm login` to login to the npm repository, then `npm publish` to publish the package to repository. Then other people can install the package like the following
* npm install txgz999-testmd1
* npm install txgz9990testmd1@1.0.0
Our package goes to the node_modules/txgz999-testmd1 sub-folder, and can be used via the `require` call.

##### the node_modules/.bin folder

We have seen 
* node script files that can be executed in the command line as `node`
* node module files that can be invoked by node script/module files using `require`, and such files can be put in npm repository and used by other users

But how can we distribute script files to other users to use from the command line? Say, we have test.js as part of the package txgz999-testmd1, and a user has installed it, then that user has test.js in the node_modules/txgz999-testmd1/ folder, and he can run from command line
```cmd
node node_modules/txgz999-testmd1/test.js
```

But the package owner can do some thing to make the user's life ealier. If we, as the package owner, add the following content in the package.json of the package:
```json
"bin": {
    
    "say-hello": "./test.js"
  
},
```
then once a user installs the package, there will be 3 files in the node_modules/.bin/ folder:
* say-hello
* say-hello.cmd
* say-hello.ps1
that user can add in the package.json of his project something like the following:
```json
  "scripts": {
    "my-test": "say-hello"
  },
```
then he can run from the command line:
```cmd
npm run my-test
```
That is the way we use scripts provided by dev dependencies.

##### npm package vs Node module

https://docs.npmjs.com/about-packages-and-modules

The npm registry contains packages, many of which are also Node modules, or contain Node modules. Read on to understand how they differ and how they interact.

A package is a file or directory that is described by a package.json file. A package must contain a package.json file in order to be published to the npm registry. 