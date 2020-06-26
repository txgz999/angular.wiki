##### Workspace with multiple projects
When we use `ng new` to create an Angular workspace with a default application project, about 30,000 files are created. Most of them are node modules in the node_modules sub folder. It takes too much space if we create many test applications this way. A better approach is to create one workspace to hold multiple test application projects, in this way all these projects share the same set of node modules:
```cmd
ng new ngTest —-create-application=false
cd ngTest
ng g application app200625 —-routing=true —-minimal=true —-skip-tests=true
ng g component comp1 —-project=app200625
ng serve -o app200625
```

Notice that when we create project this way, there is no prompt asking if we want the new project to supporting routing, so we better use the option `—-routing=true`. Another thing to notice is normally when we try to create a project, actually two projects are created and the second one, with the -e2eas suffix to the project name, is for testing the first project. We can avoid the creation of the second project using the option `—-minimal=true`. The option `—-skip-tests=true` avoid the creation of those .spec.ts files.

All the projects created this way are inside the projects sub folder, and the first project created becomes the default project, set in angular.json. I expect we should switch the default project setting when we start working on one particular project, so we don’t need to specify project name in various ng cli commands.

* Visual Studio: One solution contains multiple projects
* Angular CLI: One workspace contains multiple projects (application projects and library projects)
* Android Studio: One project contains multiple modules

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
Therefore the object `console` defined in node_modules/@types/node/index.d.ts can be just used without the need of `import`.
```tsx
declare var console: Console;
```

