##### Workspace with multiple projects
When we use `ng new` to create an Angular workspace with a default application project, about 30,000 files are created. Most of them are node modules in the node_modules sub folder. It takes too much space if we create many test applications this way. A better approach is to create one workspace to hold multiple test application projects, in this way all these projects share the same set of node modules:
```cmd
ng new ngTest —-create-application=false
cd ngTest
ng g application app200625 —-routing=true —-minimal=true
ng g component comp1 —-project=app200625
ng serve -o app200625
```

Notice that when we create project this way, there is no prompt asking if we want the new project to supporting routing, so we better use the option `—-routing=true`. Another thing to notice is normally when we try to create a project, actually two projects are created and the second one, with the -e2eas suffix to the project name, is for testing the first project. We can avoid the creation of the second project using the option `—-minimal=true`.

All the projects created this way are inside the projects sub folder, and the first project created becomes the default project, set in angular.json. I expect we should switch the default project setting when we start working on one particular project, so we don’t need to specify project name in various ng cli commands.

* Visual Studio: One solution contains multiple projects
* Angular CLI: One workspace contains multiple projects (application projects and library projects)
* Android Studio: One project contains multiple modules