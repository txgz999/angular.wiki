

from E:\demo
1. ng new my-workspace --create-application=false
1. cd my-workspace
1. code . (check angular.json to see packages is empty)
1. ng g library my-lib (check angular.json to see my-lib/architect/build uses build-ng-packagr, and my-lib is the defaultProject, in tsconfig.json, path to the my-lib module is dist/my-lib, which is the dest folder specified in projects/my-lib/ng-package.json) 
5) ng g application my-test-app
