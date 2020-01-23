Schematics provides a way to create and modify files.

* Tomas Trajan, [Total Guide To Custom Angular Schematics](https://medium.com/@tomastrajan/total-guide-to-custom-angular-schematics-5c50cf90cdb4) (notice the need of using --debug=false in the schematics command)
* https://brianflove.com/2018/12/15/ng-add-schematic/
* https://www.npmjs.com/package/@angular-devkit/schematics

### Steps

1) install schematics tool
* `npm install -g @angular-devkit/schematics-cli`

2) create schematics project (notice this is just a node project, not an Angular project)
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
This file may contain multiple schematics. The `hello` schematic implementation is defined in the `factory` node, which points to the a function hello in the hello/index.js file. This file will be generated from the typescript source code file hello/index.ts in the build process:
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
tree.create(`${_options.name}.html`, `<h1>Hello ${_options.name}</h1>`);
```
* `npm run build`, now the hello/index.js is generated
```javascript
function hello(_options) {
    return (tree, _context) => {
        tree.create(`${_options.name}.html`, `<h1>Hello ${_options.name}</h1>`);
        return tree;
    };
}
exports.hello = hello;
```
* we can now use it from the project folder
* `schematics .:hello --name=test1 --debug=false // a new file test1.html is created`

We can also use it in any folder in the same drive (I believe) using the relative path
> `schematics <relative-path-to-collection.json>:<schematic-name> [...options]`
* `D:\notes\test200123>schematics .\hello\src\collection.json:hello --name=test1 --debug=false`
* `D:\notes\test200122>schematics ..\test200123\hello\src\collection.json:hello --name=test1 --debug=false`
It seems to me the relation path should starts with either .\ or ..\, and starting with folder name sometimes does not work.

3) use in an Angular project
* we can add the schematics package to global node modules using `npm link` or publish it to npm using `npm publish` (we may need to modify package.json to give the schematics project a unique package name)

in a parent folder
* `ng new hellotest`
* `cd hellotest`
* `npm link txgz999-hello` or `npm install txgz999-hello`, depends on where the schematics is
> `schematics <package-name>:<schematic-name> [...options]`
* `schematics txgz999-hello:hello --name=test2`
* `ng generate txgz999-hello:hello --name=test3`

Notice now `schematics` and `ng generate` behave the same.

# List Schematics in a Collection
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