##### Table
https://material.angular.io/components/table/overview

* import `MatTableModule`, also import `MatSortModule`, `MatPaginatorModule` if we want to add sorting and paging feature, respectively

```html
<table mat-table [dataSource]="dataSource">
  ...
  <!-- Symbol Column -->
  <ng-container matColumnDef="symbol">
    <th mat-header-cell *matHeaderCellDef> Symbol </th>
    <td mat-cell *matCellDef="let element"> {{element.symbol}} </td>
  </ng-container>

  <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
  <tr mat-row *matRowDef="let row; columns: displayedColumns;"></tr>
</table>
```
What does `let row` do? See https://stackoverflow.com/questions/59748312
```html
  <tr mat-header-row *matHeaderRowDef="displayedFilterColumns"></tr>
```
```ts
displayedColumns: string[] = ['position', 'name', 'weight', 'symbol'];
```
Most often we see the same array, `displayedColumns`, appear in both `mat-header-row` and `mat-row`, but that does not need to be always true. For example, we can add a second `mat-header-row` to display column-level filters, then its definitions might look like the following:
```html
  <ng-container matColumnDef="symbol_filter">
    <th mat-header-cell *matHeaderCellDef> 
      <input [(ngModel)]="filter.symbol" 
          (ngModelChange)="applyFilter()" > 
    </th>
  </ng-container>

  <tr mat-header-row *matHeaderRowDef="displayedFilterColumns"></tr>
```
```ts
filter = { position: '', name: '', weight: '', symbol: ''};
displayedFilterColumns: string[] = ['position_filter', 'name_filter', 'weight_filter', 'symbol_filter'];
```

##### Add filter to Table
```html
<table mat-table
  [dataSource]="dataSource">
   ...
</table>
```
where `dataSource` can be an array of objects, e.g. `T[]`, in the simplest situations, or a `MatTableDataSource<T>` with `data` property points to an array of objects `T[]`.

Material does not provide the visual interface for the filters. It only provides functions and property to the data source `MatTableDataSource<T>` to support filtering.

To add filters to the table, we need to set two things:
* the filtering criteria is passed to the string property named `filter`
* a function that can tell for each element in that data source if it meets the filtering criteria is passed to the function property named `filterPredicate`. Based on input argument of data element and filtering criteria, the function returns a boolean value: true means the element meets the criteria, false means not

Every time `filter` is set, `filterPredicate` would be called, which causes the table to refresh to only shows those elements meet the filtering criteria. If we want to filter on multiple columns together, how can we put all criteria in one string value? We often might express the criteria as a data object with multiple properties. How can we pass this object as a string? The string just needs to be a string representation of the object. We have the freedom to choose the way we like for this representation since the only requirement is in the `filterPredicate` function we are able to retrieve the criteria from that string. A common approach is to use the json serialization.

Material provides a default implementation of `filterPredicate`, which convert the data element to a string by concatenate the string values of its properties, then check if that string contain the value passed by `filter`.

```ts
ngOnInit(): void {
  this.dataSource.data = ELEMENT_DATA;

  this.dataSource.filterPredicate = (rowData, filter) => this.filterData(rowData, filter);
}

private filterData(rowData: any, filter: string): boolean {
  let filterValue = JSON.parse(filter);
  if (rowData.name.indexOf(filterValue.name) >= 0) return true;
  return false;
}
```
```ts
this.dataSource.filter = JSON.stringify({ name: "l" });
```

Although the code above works, normally we would get filtering values from user input instead of having a hard-coded filtering value. Then we need to provide the visual interface for user to enter the filtering value, e.g. proving a textbox to get the filtering value.
```html
<ng-container matColumnDef="name">
  <th mat-header-cell *matHeaderCellDef> Name
    <br> <input [(ngModel)]="filter.name" (keyup)='applyFilter($event)'>
  </th>
  <td mat-cell *matCellDef="let element"> {{element.name}} </td>
</ng-container>
```
```ts
filter = { name: "" };

applyFilter() {
  this.dataSource.filter = JSON.stringify(this.filter);
}
```

As we can see the flow of the filtering are as follows
* user enters filtering criteria
* in a proper event listener, get user filtering criteria and assign to the `filter` property of the data source
* the `filterPredicate` function is called to get a subset of the data elements
* the table refreshes to display that subset of the data elements only

In a sense, `filter` and `filterPredicate` are not absolute essential for supporting filtering, we can instead just update the `data` property directly, i.e. use the following flow instead
* user enters filtering criteria
* in a proper event listener, get user filtering criteria and use it to get a subset of the data elements that meet the criteria
* assign that subset of the data elements to the `data` property of the data source
* the table refreshes to display that subset of the data elements only

##### Dialog

To display a dialog box, we need to have two components, the first one is the page that opens the dialog box, the second one is the component displayed inside the dialog box. I will call them page component and dialog component respectively.

The dialog box does not include even the close button, which needs to be added in the dialog component. The dialog feature provides an `open` method to `MatDialog`, which can be injected to the constructor of the page component. Then the page can call this method and pass the dialog component to it as a parameter. So the dialog component needs to be an entry component. When we call this method, we get a `MatDialogRef` object back, and we can add a listener to its `afterClosed` method. The dialog component can get a `MatDialogRef` in its constructor, and calls its `close` method to close the dialog box.

How can these two components exchange data? The `open` method accepts a `data` parameter, and that is the place page component passes data to the dialog component. Then the dialog component can inject a `MAT_DIALOG_DATA` to get the data passed from the page component.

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
