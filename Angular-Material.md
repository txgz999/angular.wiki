##### Angular Material
Angular Material Design provides a set of UI components to use in the Angular applications. It is very easy to set up (see https://material.angular.io/guide/getting-started). Basically after creating an Angular project, run
```cmd
ng add @angular/material
```
Then to use an Angular Material Design component, first we add the corresponding module (each component has its own module) in the app.module.ts, then in the component template file, use the material component
```javascript
import { MatButtonModule } from '@angular/material/button';

@NgModule({
  imports: [
    MatButtonModule,
    ...
  ],
```
```html
<button mat-button>Basic</button>
```
There are some schematics added to Angular CLI to make creating components containing complex Angular Material Design component easier
```cmd
ng generate @angular/material:table <component-name>
```
Notice that when we use material component this way, we do not need to import the component module to app.module.ts first, this call would import relevant components automatically. For example, run the code above would import `MatTableModule`, `MatPaginatorModule`, and `MatSortModule` automatically. For details, see https://material.angular.io/guide/schematics.

Since each component resides in their own module, and there does not exist a module that expose all these modules. If we want to use many Material components, it is more convenient to create a separate module (e.g. material.module.ts), import and export all these component modules, then import it from the main module (app.module.ts). For details, see the discussion in https://stackoverflow.com/questions/45166844/how-to-import-angular-material-in-project.
