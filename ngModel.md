`ngModel` is a directive that supports two-way data binding.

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
checkboxValue = true;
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