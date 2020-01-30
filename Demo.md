### Create Angular Library with Schematic Support
1. Angular library project
1. Schematics
1. Add schematics to library

Just like
```cmd
ng add ng-zorro-antd
ng g ng-zorro-antd:form-normal-login login
```
I am going to show how to create our own versions of library and schematics to be used like
```cmd
ng add my-lib
ng g my-lib:my-schematic [options]
```

##### Angular library project

From E:\demo
1. ng new my-workspace --create-application=false
1. cd my-workspace
1. code . 
   1. check angular.json to see packages list is empty
1. ng g library my-lib 
   1. check angular.json to see my-lib/architect/build uses build-ng-packagr, and my-lib is the defaultProject
   1. check tsconfig.json, the path to the my-lib module is set to dist/my-lib, which is the dest folder specified in projects/my-lib/ng-package.json 
1. ng g application my-test-app
