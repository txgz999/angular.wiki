##### Dialog

To display a dialog box, we need to have two components, the first one is the page that opens the dialog box, the second one is the component displayed inside the dialog box. I will call them page component and dialog component respectively.

The dialog box does not include even the close button, which needs to be added in the dialog component. The dialog feature provides an `open` method to `MatDialog`, which can be injected to the constructor of the page component. Then the page can call this method and pass the dialog component to it as a parameter. So the dialog component needs to be an entry component. When we call this method, we get a `MatDialogRef` object back, and we can add a listener to its `afterClosed` method. The dialog component can get a `MaDialogRef` in its constructor, and calls its `close` method to close the dialog box.

How can these two components exchange data? The `open` method accepts a `data` parameter, and that is the place page component passes data to the dialog component. Then thedialog component can inject a `MAT_DIALOG_DATA` to get the data passed from the page component.

When the `close` method has one parameter. The dialog component can put the data here to pass to the page dialog. Then when `afterClosed` gets called, the parameter contains the data passed from the `close` method.

Material provides several directives that can be used in the dialog component template, to add title, content, close and cancel buttons, with consistent styles.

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
