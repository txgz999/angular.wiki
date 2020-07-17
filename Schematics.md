Schematics is a scaffolding code generation tool. It is a backbone to the Angular CLI.

##### Debug in VS Code
Following https://medium.com/@angularlicious/how-to-debug-an-angular-schematic-using-visual-studio-3bbe4fde8fd8

Remember
* run `npm run build`
* install @angular-devkit/schematics-cli as a dev dependency in our schematics project
* set break point inside our schematic function code
* from Run->Add Configuration, add a Node launch configuration file, need to set proper program and args values

Say our schematic name is my-component which takes a name option, i.e. we can run the schematics in cmd as follows
```cmd
schematics .:my-component --name=hello
```
Then our launch.json should looks like
```json
{
    "version": "0.2.0",
    "configurations": [        
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Program",
            "program": "${workspaceFolder}/node_modules/@angular-devkit/schematics-cli/bin/schematics.js",
            "args": [
                ".:my-component",
                "--name=hello"
            ],
            "outFiles": []
        }
    ]
}
```

##### Resources

* Matt Raible, [Create Your First Angular Schematics](https://dzone.com/articles/create-your-first-angular-schematics) (for the my-component example, need to run `npm i -D @schematics/angular` first)
* Tomas Trajan, [Total Guide To Custom Angular Schematics](https://medium.com/@tomastrajan/total-guide-to-custom-angular-schematics-5c50cf90cdb4) (notice the need of using --debug=false in the schematics command)
* Tomas Trajan, [How To Create Your First Custom Angular Schematics With Ease](https://medium.com/@tomastrajan/%EF%B8%8F-how-to-create-your-first-custom-angular-schematics-with-ease-%EF%B8%8F-bca859f3055d)
* Brian F Love, [Angular Schematics Tutorial](https://brianflove.com/2018/12/11/angular-schematics-tutorial/)
* Brian F Love, [NG Add Schematic](https://brianflove.com/2018/12/15/ng-add-schematic/)
* [Generating Custom Code With The Angular CLI And Schematics](https://www.softwarearchitekt.at/aktuelles/generating-custom-code-with-the-angular-cli-and-schematics/)
* https://www.npmjs.com/package/@angular-devkit/schematics
* Matt Raible, [Use Angular Schematics to Simplify Your Life](https://developer.okta.com/blog/2019/02/13/angular-schematics) (lists many useful resources)
* Alyssa Nicoll, [The What and How of Angular Schematics: The Super Simple Version](https://www.telerik.com/blogs/the-what-and-how-of-angular-schematics-the-super-simple-version)
* Hans, [Schematics — An Introduction](https://blog.angular.io/schematics-an-introduction-dc1dfbc2a2b2)
* Matt Vaughn, [Add and Debug Schematic Projects in an Angular Workspace](https://medium.com/angularlicious/add-and-debug-schematic-projects-in-an-angular-workspace-c037fbe2930e) Previously the utility package is provided by third party, now it is part of @schematics/angular

### Steps

1) install schematics cli tool globally
* `npm install -g @angular-devkit/schematics-cli`

2) create a schematics project (notice this is just a npm project, not an Angular project)
* `schematics blank hello`
* `cd hello`
* (optional) `code .` to observe files generated: a schematic collection file is created in src/collection.json, which contains one schematic named `hello`:
```json
"schematics": {
    "hello": {
      "description": "A blank schematic.",
      "factory": "./hello/index#hello"
    }
  }
```
This file may contain multiple schematics. The `schematics` command allows us not only to create new schematics project (with one schematic of the same name), but also add more schematics to an existing schematics project, i.e. to the same schematics collection.
```cmd
cd hello
schematics blank hello2
schematics blank hello3
```
Then two schematics folder src/hello2 and src/hello3 are created, in parallel to the existing src/hello folder. Moreover the collection.json is updated to include these two new schematics in the collection. There is nothing special to the schematic hello created with the project, and we can delete it by removing it from the collection.json as well as deleting src/hello.

The `hello` schematic implementation is defined in the `factory` node, which points to the a function hello in the hello/index.js file. This file will be generated from the typescript source code file hello/index.ts in the build process:
```javascript
-- index.ts
export function hello(_options: any): Rule {
  return (tree: Tree, _context: SchematicContext) => {
    return tree;
  };
}
```
* make the build-in dummy schematic `hello` a little interesting: modify src/hello/index.ts to add the following line, which create a file, with name specified by user:
```
tree.create(`hello.txt`, `Hello ${_options.name}!`);
```
* `npm run build`, now the hello/index.js is generated
```javascript
function hello(_options) {
    return (tree, _context) => {
        tree.create(`hello.txt`, `Hello ${_options.name}!`);
        return tree;
    };
}
exports.hello = hello;
```

3) consume the schematics

3a) we can now use it from the project folder
* `schematics .:hello --name=Test --debug=false // a new file hello.txt is created`

3b) we can also use it in any folder in the same drive (I believe) using the relative path
> `schematics <relative-path-to-collection.json>:<schematic-name> [...options]`
* `D:\notes\test200123>schematics .\hello\src\collection.json:hello --name=Test --debug=false`
* `D:\notes\test200122>schematics ..\test200123\hello\src\collection.json:hello --name=Test --debug=false`

It seems to me the relative path should start with either `.\` or `..\`, and starting with folder name sometimes does not work.

3c) we can create a symlink in global node modules folder to this schematics package
* `npm link`

then we can use it in any folder
> `schematics <package-name>:<schematic-name> [...options]`
* `schematics hello:hello --name=Test`

Notice the package name may not be same as the schematics project name, it is specified as the value of the name attribute in the package.json file.

3d) we can publish our schematics package to the npm repository, then anyone can install and use it. But before we do that, we better give our schematics a unique package name:
* change package.json to have
```json
"name": "txgz999-hello",
```
* `npm login`
* `npm publish`

Or we can make our package as a scoped package:
```json
"name": "@txgz999/hello-schematics",
```
```cmd
npm publish --access=public
```

Now any one can install this package in any folder and use it there
* `npm install txgz999-hello -D`
* `schematics txgz999-hello:hello --name=Test`

In the last two approaches, `--debug=false` is not needed.

4) use in an Angular project, from a parent folder
* `ng new hellotest`
* `cd hellotest`
* `npm install txgz999-hello` or `npm link txgz999-hello`, depends on if the package is in the npm reposiroty or a symlink is created in the global node modules folder
* `schematics txgz999-hello:hello --name=Test`
* `ng generate txgz999-hello:hello --name=Test`

Notice now `schematics` and `ng generate` behave the same, which means
```ng generate schematics-package-name:schematic-name [...options]``` 
is the same as 
```schematics schematics-package-name:schematic-name [...options]```

It took me a few days to verify the statement above. `ng generate` does not work as expected at home, then I checked it works in my office. The difference is the Angular CLI at home is version 8.0.6, and the one in office is version 8.3.23. Once I update it at home, even just the local version, the problem is resolved.

But
```ng add schematics-package-name [...options]``` 
is not the equivalent to 
```schematics schematics-package-name:ng-add [...options]```
`ng add` will always runs and install the schematics package even if the `ng-add` schematic does not exist in this schematics. `ng-add` serves like an event handler, which is called to do additional work during the installation. If it does not exist, an error would appear (assuming the name of the schematics package is my-schematics)
> An unhandled exception occurred: Schematic "ng-add" not found in collection "my-schematics"

`schematics` command considers @schematics/schematics, installed in the global node modules folder, as the default schematics collection package and its name can be omitted when using it. Thus the following two are equivalent:
* `schematics blank hello`
* `schematics @schematics/schematics:blank hello`

Similarly `ng generate` considers @schematics/angular, normally installed in the node modules folder of each Angular workspace, as the default schematics collection package, Thus the following two are equivalent:
* `ng generate component hello`
* `ng generate @schematics/angular:component hello`

Compare with the T4 template tool used in .NET, T4 is based on template, and the template decides the output file. It can only generate new file, cannot modify exiting file, and one template generate one output file. This tool is schematic driven, each schematic can use multiple templates to generate multiple files. It can also modify existing files.

### Add a schema to the schematic
Add the following file, schema.json, in the hello schematic folder
```json
{
  "$schema": "http://json-schema.org/schema",
  "id": "SchematicsHelloSchematic",
  "title": "My Hello Schema",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Your Name",
      "x-prompt": "What is your name?"
    }
  },
  "required": ["name"]
}
```
and modify the collection.json to add a schema attribute:

```json
    "hello": {
      "description": "A blank schematic.",
      "factory": "./hello/index#hello",
      "schema": "./hello/schema.json"
    }
```
Now the `hello` schematic can only take the `name` option. Moreover due to `x-prompt` setting, a prompt of "What is your name?" would appear when we run
``` cmd
schematics txgz999-hello:hello
```

### List Schematics in a Collection

```
--list-schematics   List all schematics from the collection, by name. A collection name
                        should be suffixed by a colon. Example: '@schematics/schematics:'.
```

```
D:\Notes\test200123\my-workspace2>schematics @schematics/schematics: --list-schematics
blank
schematic

D:\Notes\test200123\my-workspace2>schematics @schematics/angular: --list-schematics
appShell
application
class
component
directive
enum
guard
interface
library
module
pipe
service
serviceWorker
universal
webWorker
```