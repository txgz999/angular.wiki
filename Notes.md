##### Workspace with multiple projects
When we use `ng new` to create an Angular workspace with a default application project, about 30,000 files are created. Most of them are modules in the node_modules sub folder. It takes too much space if we create many test applications this way. A better approach is to create one workspace to hold multiple test application projects:
```cmd
ng new ngTest —-create-application=false
cd ngTest
ng g application app200625 —-routing=true
ng g component comp1 —-project=app200625
ng serve -o app200625
```
All the projects created this way are inside the projects sub folder, and the first project created becomes the default project, set in angular.json.

* Visual Studio: One solution contains multiple projects
* Angular CLI: One workspace contains multiple projects (application projects and library projects)
* Android Studio: One project contains multiple modules