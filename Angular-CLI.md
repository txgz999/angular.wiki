##### Multiple versions of CLI in the same machine
Use npx, e.g.
```cmd
npx -p @angular/cli@6.0.0 ng new my-project
// use npx prefix to every command that uses ng as follows
// npx look for the ng command exists locally in ./node_modules/.bin/ directory and executes it
```
For details, see https://stackoverflow.com/questions/43018777/angular-cli-different-versions-in-the-same-computer.

##### Workspace with multiple projects
When we run `ng new` with no options, what get created are an Angular workspace, a default application project and a test project (in the e2e folder). About 30,000 files are generated, most of them are node module files in the node_modules folder. We can add more projects in this workspace using `ng g application` for application project and `ng g library` for library project. Those projects are stored in the projects folders. When we run the first command, an application project is crated in the projects/new-project-name folder and a test project is created in the projects/new-project-name-e2e folder. Then what is the root of that default folder? It is the same as the workspace root folder. One big advantage of having multiple projects in a workspace is they all share the same set of node modules, thus it is really light-weight to create a new project in an existing workspace that already contains projects. Only about 20 files are generated for a new project.

Conceptually such two-level structure also exist in other places:
* Angular CLI: One workspace contains multiple projects
* Android Studio: One project contains multiple modules
* Visual Studio: One solution contains multiple projects

We can also create an Angular workspace without adding any project, then add projects afterwards:
```cmd
ng new ngTest --create-application=false
cd ngTest
ng g application app200625 --minimal=true
ng g component comp1 --project=app200625
ng serve -o app200625
```
Normally when we try to create a project using `ng new` or `ng g application`, actually two projects are created. The second one, with the -e2e suffix to the project name, is created for testing the first project. The option `--minimal=true` avoids the creation of the second project. In CLI 10, this option also avoids to create unit testing files (those having .spec.ts suffix in name) and it also embeds template and style inside component class file, because it adds the following to the angular.json file for that project:
```json
"@schematics/angular:component": {
  "inlineTemplate": true,
  "inlineStyle": true,
  "skipTests": true
},
```
In CLI 7, we need to add them manually if we need them. Also When we create project this way in CLI 7, there is no prompt asking if we want the new project to support routing, so we better use add the option `--routing=true`. It is not needed anymore in CLI 10.

All the projects created this way are inside the projects sub folder, and the first project created becomes the default project, set in angular.json. 
```json
  "defaultProject": "app200625"
```
I expect we should switch the default project setting when we start working on one particular project, so there is no need to specify project name in various ng cli commands.

##### .spec.ts
Whenever we create a new component or a service using `ng g`, a file with suffix .spec.ts is created with other files we need. Do we really need this file? No, this file is only used for unit testing purpose. We can avoid creating it at project level or at file level:
```cmd
ng new my-workspace-name --skipTests // which applies to the default application project
ng g application my-application-name --skipTests
ng g component --specTests my-component-name
```
For details, see https://stackoverflow.com/questions/37502809/what-are-the-spec-ts-files-generated-by-angular-cli-for. When we use the that option at project level, a special setting is added to Angular.json at the schematics section for that project
```cmd
"@schematics/angular:service": {
  "skipTests": true
}
```
and we can modify this option for an existing project there. For details, see https://tutorialsforangular.com/2019/12/31/skipping-tests-in-angular-cli/.

##### Component in single file
Normally when we create a component using `ng g component`, three or four files are created, depends on if we skip the unit testing file. But I often see sample components contain inline template and inline style, probably for simplicity purpose. We can do that in ng cli:
```cmd
ng g component my-comp1 --inline-template=true --inline-style=true
```
We can also set this preference in angular.json, see https://dev.to/sumitkharche/generate-component-with-inline-template-and-style-using-angular-cli-4ck2.
```json
"schematics": {
  "@schematics/angular:component": {
    "inlineTemplate": true,
    "inlineStyle": true
  }
},
```
The command above still creates a new folder for the new component even through the folder contain only one file. We can also use the `--flat`` object to create the component file in the parent folder:
```cmd
ng g component my-comp1 --inline-template=true --inline-style=true --flat=true
```

### Create First CLI Project

It is very easy to create an Angular project using Angular CLI:
```
ng new my-first-app
cd my-first-app
ng serve // the web site is running at http://localhost:4200/
```
see https://cli.angular.io/.

The angular.json file contains many important settings for this project:
```json
"index": "src/index.html",
"main": "src/main.ts",
```
The page to display on the web site comes from the content defined in the "index" file, but that file is not a regular html file, because it contains a custom tag `app-root`:
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>MyFirstApp</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
``` 
"main" is a typescript file that Angular can execute to convert the `app-root` tag to DOM elements. The way it does that is this "main" file bootstraps a NgModule class `AppModule`:
```tsx
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

if (environment.production) {
  enableProdMode();
}

platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.error(err));
```
and the bootstrap module `AppModule` bootstraps a component `AppComponent`:
```tsx
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
Then the bootstrap component understands that custom tag and can generate DOM elements from it:
```tsx
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'my-first-app';
}
```

### Examine External Symbols in main.ts
Let us examine external symbols in main.ts
```tsx
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

if (environment.production) {
  enableProdMode();
}

platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.error(err));
```
It contains the following external symbols:
* environment: object
* enableProdMode: function
* platformBrowserDynamic: function
* AppModule: class
* console

The first 4 are available to use because of the use of `import`, but the last one is not `import`ed. How come we can just use it? See the explanation in https://www.typescriptlang.org/docs/handbook/tsconfig-json.html:
> By default all visible “@types” packages are included in your compilation. Packages in node_modules/@types of any enclosing folder are considered visible; specifically, that means packages within ./node_modules/@types/, ../node_modules/@types/, ../../node_modules/@types/, and so on.

> If typeRoots is specified, only packages under typeRoots will be included. 

In our project generated from CLI, the angular.json has the folloing line:
```json
"tsConfig": "src/tsconfig.app.json",
```
and the file src/tsconfig.app.json extends from tsconfig.json:
```json
  "extends": "../tsconfig.json",
```
and the tsconfig.json contains the following line
```json
"typeRoots": [ "node_modules/@types" ],
```
Therefore the object `console` defined in node_modules/@types/node/index.d.ts can be just used without the need of using `import`.
```tsx
declare var console: Console;
```