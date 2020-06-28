##### Hashtag (Template Reference Variable)
https://angular.io/guide/template-syntax
> A template reference variable is often a reference to a **DOM element** within a template. 

```html
<input type="text" #t /><span #s></span><br>
<button (click)="s.innerText='Done'; t.value='';">Clear</button>
```
Where `t` is a HtmlInputElement, and `s` is a HtmlSpanElement, which inherits from HtmlElement.

> It can also refer to a directive (which contains a component), an element, TemplateRef, or a web component.

```html
<form #itemForm="ngForm" (ngSubmit)="onSubmit(itemForm)">
  <label for="name">Name 
      <input class="form-control" name="name" ngModel required />
  </label>
  <button type="submit">Submit</button>
</form>

<div [hidden]="!itemForm.form.valid">
  <p>{{ submitMessage }}</p>
</div>
```

https://angular.io/api/forms/NgForm#description:
> As soon as you import the FormsModule, ngForm directive becomes active by default on all <form> tags. You don't need to add a special selector. You optionally export the directive into a local template variable using ngForm as the key (ex: #myForm="ngForm").

* [Handle Template Reference Variables with Directives](https://medium.com/angular-in-depth/handle-template-reference-variables-with-directives-223081bc70c2)


Template reference variable can be used inside the template only. If we need to use it in component, we either pass this variable to a method call, or need to use the `ViewChild` decorator to refer to it:
```typescript
@ViewChild('t') tf: ElementRef;

ngOnInit(): void {
  this.tf.nativeElement.value = 'Hello';
}
```
Notice that the variable `tf` is not a HtmlInputElement but an ElementRef.

There are features introduced in Angular 5. Before that, we can only do similar things through data binding. 

See also
* https://itnext.io/working-with-angular-5-template-reference-variable-e5aa59fb9af
