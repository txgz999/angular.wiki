https://angular.io/guide/reactive-forms

###### form control
```typescript
name = new FormControl('John Smith’);
```
```html
<input type="text" [formControl]="name">
```

###### form group
```typescript
nameForm = new FormGroup({
  lastName: new FormControl('Smith'),
  firstName: new FormControl('John')
});
```
```html
<form [formGroup]="nameForm">
  <input type="text" formControlName="lastName">
  <input type="text" formControlName="firstName">
  <button type="submit">Submit</button>
</form>
```

The `ngSubmit` event is brought to every form once `FormsModule` is imported:
```html
<form [formGroup]="nameForm" (ngSubmit)="onSubmit">
```
```typescript
onSubmit() {
  console.log(this.nameForm.value.lastName);
}
```

Notice that formGroup directive is not for form element only, it can be applied to other elements like div and table. In these situations, we cannot use `ngSubmit` anymore. We can handle the button click event, then in the event handler, maybe send data in Ajax way via HttpClient class.

###### form builder service
The form builder service simplifies the form group object creation:
```typescript 
constructor(private fb: FormBuilder) {}

nameForm = this.fb.group({
  lastName: ['Smith'],
  firstName: ['John']
});
```

###### form validation
```typescript
nameForm = this.fb.group({
  lastName: ['Smith', [Validators.required, Validators.minLength(4)] ],
  firstName: ['John']
});
```

We can check if a form group or a form control is valid using the string value of `status` property or boolean value of the `valid` property. The `hasError` property can further tell which validation is failed.
```html
<div>{{ nameForm.status }}</div>
<div>{{ nameForm.controls['lastName'].status }}</div>
<div>{{ nameForm.controls['lastName'].hasError('required') }}</div>
<div>{{ nameForm.controls['lastName'].hasError('minlength') }}</div>
```

Based on these information, we can add visual error indication like the following:
```html
<form [formGroup]="nameForm">
  <input type="text" formControlName="lastName">
  <span *ngIf="nameForm.controls['lastName'].hasError('required')"
    style="color: red;">Last name is required</span>
  <br>
  <input type="text" formControlName="firstName">
  <button type="submit">Submit</button>
</form>
```

We can also utilize the Bootstrap class to indicate invalid fields, see
* Tomasz Kula, [Attribute Directives ❤ Angular Forms](https://netbasal.com/attribute-directives-angular-forms-b40503643089)
* https://stackoverflow.com/questions/44119219/angular-form-validation-and-bootstrap-styles.

##### markAllAsTouched

Normally we don’t want to show visual indication that a field is invalid, say a required filed is empty, until user touchs it. We can include a checking of the `touched` property to in the display condition for validation message. But when user clicks the button to submit the form, then we need to show validation message even if the field has not been touched by the user. How can we achieve that? The trick is to call `markAllAsTouched` method at that time.
