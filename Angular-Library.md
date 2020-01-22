* Tomas Trajan, [Total Guide To Custom Angular Schematics](https://medium.com/@tomastrajan/total-guide-to-custom-angular-schematics-5c50cf90cdb4) (notice the need of using --debug=false in the schematics command)
* https://angular.io/guide/creating-libraries
* https://angular.io/guide/schematics-for-libraries#schematics-for-libraries
* Will Taylor, [A complete guide to Angular libraries](https://willtaylor.blog/complete-guide-to-angular-libraries/)
* `t***9**/F***2020#S*******`

### Basic Steps to Create and Use a Angular Library

1) create an angular library for shared components, from any parent folder
* `ng new my-workspace --create-application=false`
* `cd my-workspace`
* `ng generate library my-lib`
* (optional) modify my-lib/package.json to give a unique name to the library (instead of using my-lib)
```xml
  "name": "txgz999-my-lib",
```
* `ng build`
* `cd dist/my-lib`
* `npm link`

2) create an angular application that consumes the library, from any parent folder
* `ng new my-test`
* `npm link txgz999-my-lib`
* modify app.module.ts to import my-lib module
```javascript
import { MyLibModule  } from 'txgz999-my-lib';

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
Here production use means production use of the library, not production web site. We publish the library to the npmjs web site, then install it to an angular application project, just like we install a third-party package.

1) publish to npmjs
* `ng new my-workspace --create-application=false`
* `cd my-workspace`
* `ng generate library my-lib`
* modify my-lib/package.json to give a unique name to the library
```xml
  "name": "txgz999-my-lib",
```
* `ng build`
* `cd dist/my-lib`
* `npm login`
* `npm publish`

2) create test application and install the library, from any parent folder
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
