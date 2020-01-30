# Create Angular Library with Schematics Support
1. Angular library project
1. Schematics
1. Add schematics to library

Just like
```cmd
ng add ng-zorro-antd
ng g ng-zorro-antd:form-normal-login login
```
I am going to show how to create our own libraries and schematics to be used like
```cmd
ng add my-lib
ng g my-lib:my-schematic [options]
```

### 1. Angular library project

##### 1.1 Create library and consume by application in the same workspace

From D:\demo
1. create a workspace with no projects: `ng new my-workspace --create-application=false`
1. `cd my-workspace`
1. `code .` 
   1. check angular.json to see packages list is empty
1. create a library: `ng g library my-lib` 
   1. check angular.json to see my-lib\architect\build uses build-ng-packagr, and my-lib is the defaultProject
   1. check projects\my-lib\ng-package.json to see the dest folder is dist/my-lib
   1. check tsconfig.json, the path of the my-lib module is set to dist/my-lib 
   1. check projects\my-lib\src\lib to see it contains a ng module MyLibModule and a component with selector lib-my-lib that displays "my-lib works!"
1. build library `ng build` and view the dist\my-lib folder
1. create a test application in the same workspace: `ng g application my-test-app --defaults=true`
   1. check angular.json to verify there are 2 projects now, and my-lib is still the defaultProject
1. modify my-test-app to use the component defined in my-lib
   1. modify projects\my-test-app\src\app\app.module.ts to add
       ```typescript
       import { MyLibModule } from 'my-lib';
       ```
       ```typescript
       imports: [
         BrowserModule,
         MyLibModule
       ],
       ```
   1. modify projects\my-test-app\src\app\app.component.html, remove all content then add
       ```html
       <lib-my-lib></lib-my-lib>
       ```
1. now serve the test application `ng serve -o --project=my-test-app`

##### 1.2 Consume by application on the same machine via symlink

1. `npm link dist\my-lib`
   1. a symlink is created in the global node modules folder to point to my-lib destination folder:
      > C:\Users\myusername\AppData\Roaming\npm\node_modules\my-lib -> D:\demo\my-workspace\dist\my-lib
1. create a separate application from D:\demo
   ```cmd
   ng new my-app1 --defaults=true
   cd my-app1
   code .
   ```
1. `npm link my-lib`
   1. a symlink from sub-folder named my-lib in the local node modules folder to my-lib sub-folder of the global node modules folder
      > D:\demo\my-app1\node_modules\my-lib -> C:\Users\myusername\AppData\Roaming\npm\node_modules\my-lib -> D:\demo\my-workspace\dist\my-lib
1. modify my-app1 to use the component defined in my-lib
   1. modify src\app\app.module.ts to add
       ```typescript
       import { MyLibModule } from 'my-lib';
       ```
       ```typescript
       imports: [
         BrowserModule,
         MyLibModule
       ],
       ```
   1. modify src\app\app.component.html, remove all content then add
       ```html
       <lib-my-lib></lib-my-lib>
       ```
1. now serve the application `ng serve -o`

##### 1.3 Consume by application anywhere via the npm repository

1. before we publish my-lib to the npm repository, we need to give the package a unique name, here I will use a scoped name: go back to the VS Code for D:\demo\my-workspace, edit projects\my-lib\package.json and change name and increase version number:
   ```json
   "name": "@txgz999/my-lib",   
   "version": "2.0.0",
   ```
1. rebuild from D:\demo\my-workspace: `ng build`
1. `cd dist\my-lib`, `npm login`
1. `npm publish --access=public`
1. create a separate application from D:\demo
   ```cmd
   ng new my-app2 --defaults=true
   cd my-app2
   code .
   ```
1. `npm install my-lib`
1. modify my-app2 to use the component defined in my-lib
   1. modify src\app\app.module.ts to add
       ```typescript
       import { MyLibModule } from '@txgz999/my-lib';
       ```
       ```typescript
       imports: [
         BrowserModule,
         MyLibModule
       ],
       ```
   1. modify src\app\app.component.html, remove all content then add
       ```html
       <lib-my-lib></lib-my-lib>
       ```
1. now serve the application `ng serve -o`

### 2. Schematics

1. install schematics cli tool globally
`npm install -g @angular-devkit/schematics-cli`

##### 2.1 Create schematics project and local use

From D:\demo
1. `schematics blank my-schematics`
1. `cd my-schematics`
1. `code .`
   1. in VS Code, observe src\collection.json, delete my-schematics from the schematics list, and delete the src\my-schematics folder
1. `schematics blank hello`
1. `schematics blank ng-add` 
1. in VS Code, observe again src\collection.json now contains two schematics, and the src folder content
1. modify src\hello\index.ts to add
   ```typescript
   tree.create('hello.txt', `Hello ${_options.name}`);
   ```
1. modify src\ng-add\index.ts to add
   ```typescript
   console.log('ng-add is called');
   ```
1. `npm run build`
1. `schematics .:hello --name=Test --debug=false`

##### 2.2 Consume schematics via symlink

1. `npm link`
   > C:\Users\myusername\AppData\Roaming\npm\node_modules\my-schematics -> D:\demo\my-schematics

Go back to D:\demo\my-app1
1. `schematics my-schematics:hello --name=Test`

##### 2.3 Consume schematics via the npm repository

1. In VS Code, modify D:\demo\my-schematics\package.json, to change package name
   ```json
   "name": "@txgz999/my-schematics",   
   "version": "2.0.0",
   ```
1. `npm publish --access=public`

Go back to D:\demo\my-app2
1. `npm install @txgz999/my-schematics -D`
1. `schematics @txgz999/my-schematics:hello --name=Test`
1. check hello.txt then delete it
1. `ng g @txgz999/my-schematics:hello --name=Test`
1. check again hello.txt

### 3. Add schematics to library

The schematics collection in my-schematics will be added to the my-lib package folder in the schematics sub-folder.

1. Modify D:\demo\my-workspace\projects\my-lib in VS Code
   1. modify package.json to add schematics attribute: `"schematics": "./schematics/collection.json"`
   1. modify package.json to increase version number: `   "version": "2.0.1",`
   1. `ng build`  
1. Modify D:\demo\my-schematics in VS Code
   1. modify tsconfig.json to have `"outDir": "../my-workspace/dist/my-lib/schematics",`
   1. modify package.json to have `"postbuild": "copy src/collection.json ../my-workspace/dist/my-lib/schematics/collection.json"
`
   1. `npm run build`
1. Publish: from D:\demo\my-lib
   1. `npm publish --access=public`

To consume it, from D:\demo
1. `ng new my-app3 --defaults=true`
1. `ng add @txgz999/my-lib`
1. `ng g @txgz999/my-lib:hello --name=Test`