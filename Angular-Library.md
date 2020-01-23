* https://angular.io/guide/creating-libraries
* https://angular.io/guide/schematics-for-libraries#schematics-for-libraries
* Will Taylor, [A complete guide to Angular libraries](https://willtaylor.blog/complete-guide-to-angular-libraries/)
* `t***9**/F***2020#S*******`

### Basic Steps to Create a Angular Library and Consume it via Relative Path

1) create a workspace with one library project and one application project, from any parent folder
* `ng new my-workspace --create-application=false`
* `cd my-workspace`
* `ng generate library my-lib`
* `ng generate application my-test`

2) create an angular application that consumes the library, from any parent folder
* `ng new my-test`
* `npm link txgz999-my-lib`
* modify projects/my-test/src/app/app.module.ts to import my-lib module
```javascript
import { MyLibModule } from '../../../my-lib/src/lib/my-lib.module';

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

angular.json is the workspace definition file, it lists a list of angular projects, each with its own build, for example, it contains:
* projects/my-lib/projectType: library
* projects/architect/build/builder: @angular-devkit/build-ng-package:build
* projects/my-test/projectType: application
* projects/my-test/architect/build/builder: @angular-devkit/build-angular:browser
Notice the setting for build is quite different for these two projects, that is the reason when we build a library, we get a npm package.

### Basic Steps to Create a Angular Library and Consume it via npm link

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

### Production Use
Here production use means production use of the library, not production web site. We publish the library to npm, then anyone can install it to an angular application project, just like we install a third-party package.

Basic Steps to Create a Angular Library and Consume it via npm package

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
