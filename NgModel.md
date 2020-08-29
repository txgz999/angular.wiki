`NgModel` is a directive that supports two-way data binding for input, textarea and select elements. It’s selector is `ngModel`. It belongs to `FormsModule`, therefore remember to import this module from @angular/forms package first. For details, see https://angular.io/api/forms/NgModel.

##### Text Box
```html
<input type="text" [(ngModel)]="inputValue" />{{inputValue}}
```
which can be bound to a string:
```typescript
inputValue = 'Input Value';
```

##### Text Area
```html
<textarea [(ngModel)]="textValue"></textarea>{{textValue}}
```
which can be bound to a string:
```typescript
textValue = 'This is a test';
```

##### Check Box
```html
<input type="checkbox" [(ngModel)]="checkboxValue" />{{checkboxValue}}
```
which can be bound to a boolean or a string of true/false value:
```typescript
checkboxValue = true; // or checkboxValue = 'true';
```

##### Radio Buttons
```html
<span *ngFor="let option of ['Red', 'Green', 'Blue']">
  <input type="radio" name="rbs" [value]="option" [(ngModel)]="radioValue" />
</span>
{{radioValue}}
```
which can be bound to a string:
```typescript
radioValue = 'Green';
```

##### DropDown List
```html
<select [(ngModel)]="selectValue">
  <option *ngFor="let option of ['Red', 'Yellow', 'Green', 'Blue']"
    [value]="option">{{option}}</option>
</select> 
{{selectValue}}
```
which can be bound to a string:
```typescript
selectValue = 'Yellow';
```

We can also bind dropdown list to object:
```typescript
objectOptions = [
  { FirstName: 'Cindy', LastName: 'Johnson' },
  { FirstName: 'John', LastName: 'Smith' },
  { FirstName: 'Mary', LastName: 'Harden' }
];
selectObject = this.objectOptions[1];
```
```html
<select [(ngModel)]="selectObject">
  <option *ngFor="let o of objectOptions" [ngValue]="o">{{o.FirstName + ' ' + o.LastName}}</option>
</select>
{{selectObject.FirstName + ' ' + selectObject.LastName}}
```
Notice that
* we need to use `[ngValue]` instead of `[value]`when assigning object as option value
* if we want to pre-select, set bound value to an item in the array, not an item with same property values as an item in the array, i.e. the following would not work:
```typescript
selectObject = { FirstName: 'John', LastName: 'Smith' };
``` 

##### Muiti-Select List
```html
<select multiple [(ngModel)]="msValues">
  <option *ngFor="let option of ['White', 'Red', 'Yellow', 'Green', 'Blue']"
    [value]="option">{{option}}</option>
</select>
{{msValues}}
```
which can be bound to an array:
```typescript
msValues = [ 'Yellow' ];
```

For objects,
```typescript
mobjectOptions = [
  { FirstName: 'Cindy', LastName: 'Johnson' },
  { FirstName: 'John', LastName: 'Smith' },
  { FirstName: 'Mary', LastName: 'Harden' }
];
mselectObject = [ this.mobjectOptions[1], this.mobjectOptions[2] ];

showSelection() {
  console.log(this.mselectObject);
}
```
```html
<select multiple [(ngModel)]="mselectObject" >
  <option *ngFor="let o of mobjectOptions" [ngValue]="o">{{ o.FirstName + ' ' + o.LastName }}</option>
</select>
<button (click)="showSelection()">Show Selection</button>
```

##### Attempt to implement own `ngModel`
As we know
```html
[(ngModel)]="val"
```
is equivalent to
```html
[ngModel]="val" (ngModelChange)="val=$event"
```
therefore we can implement those attributes and events directly, like follows

```typescript
@Directive({
  selector: '[myModel]'
})
export class MyModelDirective {
  constructor(private elementRef: ElementRef) {}

  @Output()
  myModelChange = new EventEmitter();
  
  @Input()
  set myModel(value: string) {
    const el = this.elementRef.nativeElement;
    if (el.tagName === 'INPUT' && el.type === 'radio') {
      if (el.value === value) el.checked = true;
    }
    else if (el.tagName === 'INPUT' && el.type === 'checkbox') {
      if (el.value == 'true') el.checked = true;
    }
    else if (el.tagName === 'SELECT' && el.type === 'select-one') {
      window.addEventListener('load', (function(){
        for (let i = 0; i < el.options.length; i++) {             
          if (el.options[i].value === value) el.options[i].selected = true;
        }
      }));
    }
    else if (el.tagName === 'SELECT' && el.type === 'select-multiple') {
      window.addEventListener('load', (function(){
        for (let i = 0; i < el.options.length; i++) {             
          if (value.includes(el.options[i].value)) el.options[i].selected = true;
        }
      }));
    }
    else {
        el.value = value;
    }
  }

  @HostListener('input')
  input() {
    const el = this.elementRef.nativeElement;
    let value;
    if (el.tagName === 'INPUT' && el.type === 'checkbox') {
        value = (el.checked) ? 'true' : 'false';
    }
    else if (el.tagName === 'SELECT' && el.type === 'select-multiple') {
      value = [];
      for (let i = 0; i < el.options.length; i++) {             
          if (el.options[i].selected)value.push(el.options[i].value);
      }
    }
    else {
      value = el.value;
    }
    this.myModelChange.emit(value);
  }
}
```

This directive can be applied to all those examples above except the last two, with the word `ngModel` being replaced by `myModel`. The last two examples don't work since they are about binding to objects and html does not support setting object as option value. But the implementation doesn't look good because it needs to treat different elements in different way, so if some day we need to support a new element, we have to modify this directive. It is better to abstract those detail outside directive definition.

##### Control Value Accessor

We now discuss how to extend the support of `NgModel` in custom components and directives.

`ngModel` is the selector of the `NgModel` directive provided in the forms API. The `control` property of this directive, of type `FormControl`, provides an object presentation of the host control that the directive applies to. So the two way binding is between the view (host control) and the `control` property of `NgModel` (model). `FormControl` is a first-class citizen in reactive forms, but sit behind the scene when we use `NgModel`. A control is an UI section that accepts user input, e.g. a textbox for user to enter data and a list of items for user to select. Such controls hold certain data, e.g. the context in a textbox and the selected items of a list. Only controls themselves know how to derive this value from UI, and user actions may change this value. A form normally contain multiple such controls. When a form is loaded, we want to pass data to these controls, so these controls can display the data we want to display, after user modify these data from UI, we want to get new values from these controls and save them. The form does not know how to get or set value for each control. The forms API provides an interface `ControlValueAccessor` that serves as the bridge between the view and the model. If a host control has component or directive that implements the `ControlValueAccessor` interface, then the form can get and set value for each control through this interface. Then the `NgModel` directive can be applied to this control to provide two-way data binding. 

`ControlValueAccessor` contains 4 methods for passing data from model to view and vice verse:
* `writeValue`: forms API calls this method to pass value from model to component/directive
* `setDisabledState`: forms API calls this method to inform the component/directive to disable the host control
* `registerOnChange`: a function provided by forms API to be called by the component/directive to pass new value to model when the control changes the value
* `registerOnTouched`: a function provided by forms API to be called by the component/directive to inform model that the control has been touched by user

In the following we develop a wrapper component to textbox that supports `ngModel`. There are multiple ways to connect `ControlValueAccessor` methods with the textbox. The first one just use bing to the textbox DOM properties and events:
```typescript
@Component({
  selector: 'my-textbox',
  template: `
    <input [value]="value" (input)="onChange($event.target.value)" 
      (focus)="onTouched()" [disabled]="isDisabled">
  `,
  providers: [{ 
    provide: NG_VALUE_ACCESSOR,
    multi: true,
    useExisting: forwardRef(() => MyTextboxComponent)
  }]
})
export class MyTextboxComponent implements ControlValueAccessor {
  value: any;
  isDisabled: boolean;
  onChange: any;
  onTouched: any;

  writeValue(obj: any): void { this.value = obj; }
  registerOnChange(fn: any): void { this.onChange = fn; }
  registerOnTouched(fn: any): void { this.onTouched = fn; }
  setDisabledState?(isDisabled: boolean): void { this.isDisabled = isDisabled; }
}
```
Then we can use this new component like the following:
```html
<my-textbox [(ngModel)]="myValue" [disabled]="myDisabled"></my-textbox>
```
where `myValue` is a property of the component whose template contains the code above. When we set a value to `myValue`, the `writeValue` method of the `MyTextboxComponent` would be called to give it the opportunity to update the DOM element. Also when we set a value boolean to `myDisabled`, the `setDisabledState` method of the `MyTextboxComponent` would be called to give it the opportunity to update the DOM element. 

Since `NgModel` directive supports textbox, we can also connect `ControlValueAccessor` methods to the textbox through this directive: 
```typescript
@Component({
  selector: 'my-textbox',
  template: `
    <input [(ngModel)]="value" (input)="onChange($event.target.value)" 
      (focus)="onTouched()" [disabled]="isDisabled">
  `,
  providers: [{ 
    provide: NG_VALUE_ACCESSOR,
    multi: true,
    useExisting: forwardRef(() => MyTextboxComponent)
  }]
})
export class MyTextboxComponent implements ControlValueAccessor {
  value: any;
  isDisabled: boolean;
  onChange: any;
  onTouched: any;

  writeValue(obj: any): void { this.value = obj; }
  registerOnChange(fn: any): void { this.onChange = fn; }
  registerOnTouched(fn: any): void { this.onTouched = fn; }
  setDisabledState?(isDisabled: boolean): void { this.isDisabled = isDisabled; }
}
```

The `control` property of the `NgModel` directive is of type  `FormControl`, and we can also set these two values from this property:
```html
<my-textbox [(ngModel)]="myValue" #n="ngModel"></my-textbox>
```
```typescript
@ViewChild('n') n: NgModel;

ngAfterViewInit(): void {
  setTimeout(() => {
    this.n.control.setValue('123');
    this.n.control.disable();
  });
}
```
The `timeout` call is necessary because otherwise we would get an error "ExpressionChangedAfterItHasBeenCheckedError: Expression has changed after it was checked", see [here](https://blog.angular-university.io/angular-debugging/).

In order to use `NgModel` directive for a host, the host needs to have a component or a directive that knows how to interpret the meaning of value of the host, which means it need to provide the `NG_VALUE_ACCESSOR` token. We can indicate our component provide this service as we do above (notice that implementing the `ControlValueAccessor` interface is not enough, and not even needed, because the concept of interface is not preserved when the code is converted from typescript to javascript, see [here](https://stackoverflow.com/questions/45659742/angular4-no-value-accessor-for-form-control/45659791), or alternatively, we can set `valueAccessor` property for the `NgModel` directive explicitly:
```typescript
@Component({
  selector: 'my-textbox',
  template: `
    <input [(ngModel)]="value" (input)="onChange($event.target.value)" 
      (focus)="onTouched()" [disabled]="isDisabled">
  `
})
export class MyTextboxComponent implements ControlValueAccessor {
  value: any;
  isDisabled: boolean;
  onChange: any;
  onTouched: any;

  constructor(@Self() ngModel: NgModel) { 
    ngModel.valueAccessor = this;
  }

  writeValue(obj: any): void { this.value = obj; }
  registerOnChange(fn: any): void { this.onChange = fn; }
  registerOnTouched(fn: any): void { this.onTouched = fn; }
  setDisabledState?(isDisabled: boolean): void { this.isDisabled = isDisabled; }
}
```

The code above relies to the `input` method to detect value change inside the textbox and import the host of this change. An alternative more generic approach is to use the `ngModelChange` event brought by the `NgModel` directive, as follows:
```html
<input [(ngModel)]="value" (onModelChange)="onChange(value)" 
  (focus)="onTouched()" [disabled]="isDisabled">
```

One more approach is to make the bound value as a get/set property, in this way we can detect its change and inform host:
```html
<input [(ngModel)]="value" (focus)="onTouched()" [disabled]="isDisabled">
```
```typescript
export class MyTextboxComponent implements ControlValueAccessor {
  _value: any;
  get value() { return this._value; }
  set value (v: any) {
    if (this._value !== v) { this._value = v; this.onChange(v); }
  }

  writeValue(obj: any): void { this._value = obj; }
  ...
}
```

Instead of using the `NgModel` directive for the textbox, we can also use the reactive form:
```typescript
@Component({
  selector: 'my-textbox',
  template: `
    <input [formControl]="tb" (focus)="onTouched()">
  `
})
export class MyTextboxComponent implements ControlValueAccessor {
  tb: FormControl;
  isDisabled: boolean;
  onChange: any;
  onTouched: any;

  constructor(@Self() ngModel: NgModel) { 
    ngModel.valueAccessor = this;
    this.tb = new FormControl({ value: '', disabled: this.disabled });
    this.tb.valueChanges.subscribe(val => {
      this.onChange(val);
    });
  }

  writeValue(obj: any): void { this.tb.setValue(obj); }
  registerOnChange(fn: any): void { this.onChange = fn; }
  registerOnTouched(fn: any): void { this.onTouched = fn; }
  setDisabledState?(isDisabled: boolean): void { this.isDisabled = isDisabled; }
}
```

The important thing to remember is there are multiple ways to connect `ControlValueAccessor` methods with the textbox, an the fact that `NgModel` supports textbox.
 
The following is an example of multi-select checkboxes of items and the value is the array of those selected items.
```typescript
@Directive({
  selector: '[appCustomSelect]',
  providers: [{       
    provide: NG_VALUE_ACCESSOR, 
    multi: true,
    useExisting: forwardRef(() => CustomSelectDirective)
  }]
})
export class CustomSelectDirective implements AfterViewInit, ControlValueAccessor { 
  _checkboxes: any[];
  onChange: any;
  onTouched: any;

  @Input('options') _options: any[];

  constructor(private elementRef: ElementRef) { 
    elementRef.nativeElement.addEventListener('change', () => { this.valueChanged(); });
  }

  ngAfterViewInit(): void {
    this._checkboxes = this.elementRef.nativeElement.querySelectorAll('input[type="checkbox"]');
  }

  valueChanged() {
    let value = [];
    for (let i=0; i<this._options.length; i++) {
      if (this._checkboxes[i].checked) value.push(this._options[i]);      
    }
    this.onChange(value);
  }

  writeValue(value: any): void {
    if (value) {
      for (let i=0; i<this._options.length; i++) {
        if (value.includes(this._options[i])) this._checkboxes[i].checked = true;
      }
    }
  }

  registerOnChange(fn: any): void { this.onChange = fn; }
  registerOnTouched(fn: any): void { this.onTouched = fn; }
  setDisabledState?(isDisabled: boolean): void {}
}
```
and we can use it as follows
```typescript
options = [ 'White', 'Red', 'Yellow', 'Green', 'Blue' ];
selectedOptions =  [ 'Yellow' ];

objectOptions = [
  { FirstName: 'Cindy', LastName: 'Johnson' },
  { FirstName: 'John', LastName: 'Smith' },
  { FirstName: 'Mary', LastName: 'Harden' }
];
selectedObjectOptions = [ this.objectOptions[1], this.objectOptions[2] ];

showSelections() {
  console.log(this.selectedObjectOptions);
}
```
```html
<div appCustomSelect [(ngModel)]="selectedOptions" [options]="options">
  <span *ngFor="let o of options"><input type="checkbox"/>{{o}}</span>
  <br>{{ selectedOptions }}
</div>
<div appCustomSelect [(ngModel)]="selectedObjectOptions" [options]="objectOptions">
  <span *ngFor="let o of objectOptions"><input type="checkbox"/>{{o.FirstName + ' ' + o.LastName}}</span>
  <br><button (click)="showSelections()">Show Selections</button>
</div>
```

##### Control Value Validation

`ngModel` does more than just two-way data binding, it also supports data validation. In order to use it for a host control, there needs to be a component or directive associated with the host that provides the service for the NG_VALIDATORS token, or we can set explicit the `validator` for the `NgModel` instance.

In the following we extend the `MyTextboxComponent` example above to support data validation.
```typescript
@Component({
  selector: 'my-textbox',
  template: `
    <input [(ngModel)]="value" (input)="onChange($event.target.value)" (focus)="onTouched()" [disabled]="isDisabled" >
  `
})
export class MyTextboxComponent implements ControlValueAccessor, Validator {
  constructor(@Self() ngModel: NgModel) { 
    ngModel.valueAccessor = this;
    ngModel.control.setValidators(ngModel.control.validator? 
      [ngModel.control.validator, this.validate]: this.validate);
  }

  value: any;
  onChange: any;
  onTouched: any;
  isDisabled: boolean;

  writeValue(obj: any): void { this.value = obj; }
  registerOnChange(fn: any): void { this.onChange = fn; }
  registerOnTouched(fn: any): void { this.onTouched = fn; }
  setDisabledState?(isDisabled: boolean): void { this.isDisabled = true; }

  validate(control: AbstractControl): ValidationErrors {
    if (control.value==='') return { 'required': {value: control.value} }
    if (control.value==='bob') return { 'badValue': {value: control.value} }
    return null;
  }

  registerOnValidatorChange?(fn: () => void): void {}
}
```
```html
<my-textbox [(ngModel)]="myValue" #n="ngModel"></my-textbox>
<div *ngIf="n.errors && n.errors.required">Name is required.</div>
<div *ngIf="n.errors && n.errors.badValue">Bad value.</div>
```
The `validate` method is called every time the value changes.

##### Resources
* [ControlValueAccessor](https://angular.io/api/forms/ControlValueAccessor)
* [Validating form input](https://angular.io/guide/form-validation)
* Netanel Basal, 
  * [Angular Custom Form Controls Made Easy](https://netbasal.com/angular-custom-form-controls-made-easy-4f963341c8e2)  
  * [Adding Integrated Validation to Custom Form Controls in Angular](https://netbasal.com/adding-integrated-validation-to-custom-form-controls-in-angular-dc55e49639ae)