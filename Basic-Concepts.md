The app.module.ts file created by CLI looks like the following:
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

### `import` vs `imports`
An Angular module file, like the code above, contains both `import`and `imports` keywords, which is a little confusing to new comers. The `import` is a javascript module feature and is also available in typescript. It is needed when we want to use symbols defined in other javascript module files or other typescript files, and it tells where these symbols defined. That app.module.ts file, as well as each component file like app.component.ts, are all typescript files, and thus they use `import` to refer to symbols defined in other typescript files. Only after importing these symbols, we can use them inside a javascript module file or typescript file. The `imports` is solely an Angular NgModule feature. According to https://stackoverflow.com/questions/39062930:
> imports makes the exported declarations of other modules available in the current module.

Therefore it is used by angular modules and applies to angular modules as well.

### Elements in an Angular Module
Other critical concepts regarding Angular module are also explained well there:
> declarations are to make directives (including components and pipes) from the current module available to other directives in the current module. Selectors of directives, components or pipes are only matched against the HTML if they are declared or imported.

> providers are to make services and values known to DI. They are added to the root scope and they are injected to other services or directives that have them as dependency.

> exports makes the components, directives, and pipes available in modules that add this module to imports.

For more explanation, see https://angular.io/guide/ngmodule-vs-jsmodule and https://angular.io/guide/ngmodule-faq.
> What classes should I add to the declarations array? Add declarable classes—components, directives, and pipes—to a declarations list. Declare these classes in exactly one module of the application. Declare them in a module if they belong to that particular module.

> What is a declarable? Declarables are the class types—components, directives, and pipes—that you can add to a module's declarations list. They're the only classes that you can add to declarations.

> What should I import? Import NgModules whose public (exported) declarable classes you need to reference in this module's component templates.

Notice the last statement. The import is for component template to use only, it does not affect the code in the component class file.
> What should I export? Export declarable classes that components in other NgModules are able to reference in their templates. You can export any declarable class—components, directives, and pipes—whether it's declared in this NgModule or in an imported NgModule. You can re-export entire imported NgModules, which effectively re-exports all of their exported classes. An NgModule can even export a module that it doesn't import.

The last sentence says we can export not only declarable classes, but also Angular modules, and what does that means? Take the following module as an example:
```js
@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

Why can we have `routerLink` in the following template file app.component.html:
```html
<a routerLink="/">Home</a>
```
That is because AppModule imports AppRoutingModule, which has RouterModule in its exports array, and thus be able to use all declarable classes in the declaration array of RouterModule, include the directive RouterLink (see https://angular.io/api/router/RouterLink):
* RouterLink is in the declarations array of RouterModule
* AppRoutingModule exports RouterModule
* AppModule imports AppRoutingModule

