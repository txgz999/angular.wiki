* https://angular.io/guide/creating-libraries
* Will Taylor, [A complete guide to Angular libraries](https://willtaylor.blog/complete-guide-to-angular-libraries/)
* https://angular.io/guide/schematics-for-libraries#schematics-for-libraries
* Brian F Love, [NG Add Schematic](https://brianflove.com/2018/12/15/ng-add-schematic/)
* Nitay Neeman, [Making an Addable Angular Package Using Schematics](https://nitayneeman.com/posts/making-an-addable-angular-package-using-schematics/) (Notice it bundles schematics-utilities inside the schematics package)
* Kashyap Mukkamala，[Building Better Angular Libraries — Part 1](https://itnext.io/building-better-angular-libraries-part-1-217b3af7a3a1)
* `t***9**/F***2020#S*******`

##### Create an Angular Library and Test it from an Application in the Same Workspace

1) create a workspace with one library project and one application project, from any parent folder
* `ng new my-workspace --create-application=false`
* `cd my-workspace`
* `ng generate library my-lib`
Notice that tsconfig.json has been modified to include a path to the build destination folder of the library:
```json
    "paths": {
      "my-lib": [
        "dist/my-lib"
      ],
      "my-lib/*": [
        "dist/my-lib/*"
      ]
    }
```
That makes possible for applications in the same workspace to consume the library locally from the library's build destination folder.
* `ng build`

Notice when a workspace contains multiple projects, 'ng build' builds only one project, which is the one specified as the defaultProject in angular.json (by default that is the first project created in this workspace.) For building other project, we need to use the project option:
* `ng build --project=my-lib`
Similarly `ng-serve` works only if the defaultProject is an application. Otherwise the following build error would appear:
> [error] Error: Cannot determine project or target for command.

2) create an angular application that consumes the library
* `ng generate application my-app`
* modify projects/my-app/src/app/app.module.ts to import my-lib module
```javascript
import { MyLibModule } from 'my-lib';

@NgModule({
   ...
  imports: [
    ... 
    MyLibModule
  ],
```
Notice the reason we can import the library module via name is the build destination path has been added to tsconfig.tson, and that is also the reason that we need to build the library first. 
* modify projects/my-app/src/app/app.component.html to use the component defined in my-lib:
```html
<lib-my-lib></lib-my-lib>
```
* `ng serve --application=my-app -o`

angular.json is the workspace definition file, it lists a list of angular projects, each with its own build, for example, it contains:
* projects/my-lib/projectType: library
* projects/my-lib/architect/build/builder: @angular-devkit/build-ng-package:build
* projects/my-app/projectType: application
* projects/my-app/architect/build/builder: @angular-devkit/build-angular:browser
Notice the setting for build is quite different for these two projects, that is the reason when we build a library, we get a npm package.

##### Create an Angular Library and Consume it via symlink

This approach creates a symlink on the global node modules folder to the library's build destination folder, so any application on the same machine to consume it via a symlink from the local node modules folder to the global node modules folder.

1) create an angular library for shared components, from any parent folder
* `ng new my-workspace --create-application=false`
* `cd my-workspace`
* `ng generate library my-lib`
* `ng build`
* `cd dist/my-lib`
* `npm link`

2) create an angular application that consumes the library, from any parent folder
* `ng new my-test`
* `npm link my-lib`
* modify app.module.ts to import my-lib module
```javascript
import { MyLibModule } from 'my-lib';

@NgModule({
   ...
  imports: [
    ... 
    MyLibModule
  ],
```
* modify app.component.html to use the component defined in my-lib:
```html
<lib-my-lib></lib-my-lib>
```
* `ng serve -o` 

3) (optional) publish the angular application to IIS
*  `ng build --base-href="/my-test/" --prod`
*  create a virtual directory in IIS, my-test, pointing to the build destination folder: my-test/dist/my-test
*  add url rewrite rule
*  then we can access the site via `http://localhost/my-test`

##### Production Use
Here production use means production use of the library, not production web site. We publish the library to the npm repository, then anyone can install it to an angular application project, just like we install a third-party package.

Basic Steps to Create an Angular Library and Consume it from npm Repository

1) create an angular library for shared components, from any parent folder
* `ng new my-workspace --create-application=false`
* `cd my-workspace`
* `ng generate library my-lib`
* modify my-lib/package.json to give a unique package name (instead of using my-lib)
```xml
  "name": "txgz999-my-lib",
```
* `ng build`

2) publish to npm
* `cd dist/my-lib`
* `npm login`
* `npm publish`

Notice we can also make the package as a scoped package, then the publish command is a little different:
```xml
  "name": "@txgz999/my-lib",
```
* `npm publish --access=public`

3) create test application and install the library, from any parent folder
* `ng new my-test`
* `cd my-test`
* `npm install txgz999-my-lib`
* modify app.module.ts to import the library
```javascript
import { MyLibModule } from 'txgz999-my-lib';

@NgModule({
   ...
  imports: [
    ... 
    MyLibModule
  ],
```
* modify app.component.html to use the component defined in my-lib:
```html
<lib-my-lib></lib-my-lib>
```
* `ng serve -o`

##### Add Schematics Support to Library

1) create library project
* `ng new my-workspace --create-application=false`
* `cd my-workspace`
* `ng generate library my-lib`

2) create schematics project
* `schematics blank schematics`
* `cd schematics`
* `schematics blank hello`
* `schematics blank ng-add`

3) edit in VS Code
* `code ../`
* delete the schematics/schematics folder
* in schematics/collection.json, delete the schematics entry
* modify schematics/hello/index.ts to add
```typescript
tree.create('hello.txt', `Hello ${_options.name}`);
```
* modify schematics/ng-add/index.ts 
```typescript
import { NodePackageInstallTask } from '@angular-devkit/schematics/tasks';
```
```typescript
_context.addTask(new NodePackageInstallTask());
```
* modify schematics/tsconfig.json to add outDir
```json
    "outDir": "../dist/my-lib/schematics",
```
* modify schematics/package.json to add postbuild task
```json
"postbuild": "copy src\\collection.json ..\\dist\\my-lib\\schematics\\collection.json"
```
* modify projects/my-lib/package.json to change name to @txgz999/my-lib
```json
  "name": "@txgz999/my-lib",
```
* modify projects/my-lib/package.json to add schematics attribute
```json
  "schematics": "./schematics/collection.json",
```

4) build
* build the library `ng build`
* `cd schematics`
* build the schematics `npm run build`

5) publish
* `cd ../dist/my-lib`
* `npm login`
* `npm publish --access=public`

6) install library in an Angular application
* `cd ../../../`
* `ng new my-app`
* `cd my-app`
* `ng add @txgz999/my-lib`
* `ng g @txgz999/my-lib:hello --name=Test`
