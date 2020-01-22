Schematics provides a way to create and modify files.

* Tomas Trajan, [Total Guide To Custom Angular Schematics](https://medium.com/@tomastrajan/total-guide-to-custom-angular-schematics-5c50cf90cdb4)

### Steps

1) install schematics tool
* `npm install -g @angular-devkit/schematics-cli`

2) create schematics project (notice this is just a node project, not an Angular project)
* `schematics blank hello`
* `cd hello`
* (optional) `code .` to observe files generated
* make the build-in dummy schematic `hello` a little interesting: modify src/hello/index.ts to add the following line, which create a file, with name specified by user:
```
tree.create(`${_options.name}.html`, `<h1>Hello ${_options.name}</h1>`);
```
* `npm run build`

3) local use of schematics
> schematics <package-name>:<schematic-name> [...options]
> schematics <relative-path>:<schematic-name> [...options]

* `schematics .:hello --name=test1 --debug=false // a new file test1.html is created`
* modify package.json to give the project a unique package name
* npm link

4) use in an Angular project, in a parent folder
* `ng new hellotest`
* `cd hellotest`
* `npm link txgz999-hello`
* `schematics txgz999-hello:hello --name=test2`
* `ng generate txgz999-hello:hello --name=test3`

Notice now `schematics` and `ng generate` behave the same.


