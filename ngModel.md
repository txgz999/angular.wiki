`ngModel` is a directive that supports two-way data binding for input, textarea and select elements.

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

##### Support `ngModel` in custom components and directives

The forms API provides `ngModel` directive that supports input, textarea and select elements. We can add support to `ngModel` for custom components and directives. The forms API provides an interface `ControlValueAccessor` as the bridge between forms API and the component/directive. Once an component/directive supports this interface, then elements this component/directive applies to may have `[(ngModel)]` attribute.