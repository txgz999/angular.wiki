##### View Child
[Using ViewChild in Angular to Access a Child Component, Directive or DOM Element](https://helpezee.wordpress.com/2019/11/02/using-viewchild-in-angular-to-access-a-child-component-directive-or-dom-element/)

##### Entry Component
https://angular.io/guide/entry-components

There are two types of Angular components, depends on its usage:
* components referenced by its selector
* components referenced by its class

The latter is called entry components, which include
* bootstrapped components
* routed components
* dynamic loaded components

All entry components, except bootstrapped components and routed components, need to be added to the EntryComponents list at module level or at the place that uses it, until Angular 9, see https://stackoverflow.com/questions/61541876/why-entrycomponents-is-not-necessary-anymore-in-angular-9-ivy-compiler.

In the following we discuss how to dynamically load components, following https://medium.com/@kevinwkds/angular-views-and-references-element-template-viewcontainer-5cdcf6b21bdb

```typescript
@Component({
  selector: 'app-example',
  template: `
    <p>
      example works!
    </p>
    <ng-container #container></ng-container>
  `,
  entryComponents: [AnotherComponent]
})
export class ExampleComponent implements AfterViewInit {
  @ViewChild("container", { read: ViewContainerRef })
  ctr: ViewContainerRef;

  constructor(private resolver: ComponentFactoryResolver) { }

  ngAfterViewInit(): void {
    const factory = this.resolver.resolveComponentFactory(AnotherComponent);
    this.ctr.createComponent(factory);
  }
}
```

* [What is the read parameter in @ViewChild for](https://stackoverflow.com/questions/37450805/what-is-the-read-parameter-in-viewchild-for)

##### Directives
* https://www.freecodecamp.org/news/angular-directives-learn-how-to-use-or-create-custom-directives-in-angular-c9b133c24442/

There are three types of Angular Directives
* Attribute Directives
* Structural Directives
* Components

Structural directive’s name always starts with an asterisk prefix, e.g. *ngIf.

An attribute directive changes the appearance and behavior of the element it applies to:
```typescript
@Directive({
  selector: 'span'
})
export class RedDirective {
  constructor(el: ElementRef) { 
    el.nativeElement.style.color = 'red';
  }
}
``` 
Notice that the selector does not need to be unique and does not need to be an attribute that applies to an element. It can be a selector of DOM element tag.

The directive above can be implemented using Renderer2 class as well, see https://www.digitalocean.com/community/tutorials/angular-using-renderer2
> The Renderer2 class is an abstraction provided by Angular in the form of a service that allows to manipulate elements of your app without having to touch the DOM directly. This is the recommended approach because it then makes it easier to develop apps that can be rendered in environments that don’t have DOM access, like on the server, in a web worker or on native mobile.
```typescript
@Directive({
  selector: 'span'
})
export class RedDirective {
  constructor(el: ElementRef, renderer: Renderer2) { 
    renderer.setStyle(el.nativeElement, 'color', 'red');
  }
}
```

The following example comes from https://helpezee.wordpress.com/2019/11/02/using-viewchild-in-angular-to-access-a-child-component-directive-or-dom-element/
```typescript
@Directive({
  selector: '[appBacon]'
})
export class BaconDirective {
  constructor(el: ElementRef, renderer: Renderer2) { 
    const bacon = renderer.createText('🥓🥓🥓 ');
    renderer.appendChild(el.nativeElement, bacon);
  }
}
```

##### Dependency Provider
https://angular.io/guide/providers

##### Entry Components

Not every component listed in the `declarations` section would be included in the final app bundle.

https://codinglatte.com/posts/angular/entry-components-angular/
> an entry component in Angular is any component that is loaded by its class, not selector.

https://stackoverflow.com/questions/39756192/what-is-entrycomponents-in-angular-ngmodule
> An entry component is any component that Angular loads imperatively by type.
>
> A component loaded declaratively via its selector is not an entry component.
>
> AppComponent and components in route definitions are entry components, but there is no need to list them in the `entryComponents` of the app module.

* https://www.c-sharpcorner.com/article/learn-about-dynamic-entrycomponent-in-angular/
* https://itnext.io/a-loader-for-your-components-with-angular-cdk-overlay-ebf5a4962e4d
```typescript
  constructor(private overlay: Overlay) { }

  showOverlay() {
    const overlayRef = this.overlay.create({
      positionStrategy: this.overlay.position().global().centerHorizontally().centerVertically(),
      hasBackdrop: true
    });
    overlayRef.attach(new ComponentPortal(LoaderComponent));
  }
```
Notice that the way to use `LoaderComponent` determines that it needs to be added to the `entryComponents`.

##### Reactive Form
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

Form Group brings a `ngSubmit` event:
```html
<form [formGroup]="nameForm" (ngSubmit)="onSubmit">
```
```typescript
onSubmit() {
  console.log(this.nameForm.value.lastName);
}
```

###### form builder service
The form builder service simplies the form group object creation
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

##### App Config
How can we have a config file, which may contain values for different servers, something like we.config in ASP.NET. See https://devblogs.microsoft.com/premier-developer/angular-how-to-editable-config-files/. The trick is the values in file needs to be available when application uses them. To achieve, we need to create a service class that provides `APP_INITIALIZER`, and we set that in the app.module.ts.

##### HttpClient

I notice that when we call get method for HttpClient object, we get json data, instead of xml, back. The reason is this call sends a http request to server with the following header
```
Accept: application/json, text/plain, */*
```
So the server knows it should send response in json format. If we access the same url from browser’s location bar directly, we would get xml back because the browser sends
```
Accept: text/html, application/xhtml+xml, application/xml;q=0.9, 
        image/webp, image/apng, */*;q=0.8, pplication/signed-exchange;v=b3;q=0.9
```
In Chrome, and 
```
Accept: text/html, application/xhtml+xml, application/xml;q=0.9, 
        image/webp, */*;q=0.8
```
in Firefox.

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

### host vs @HostBinding/@HostListener

host attribute is a way to set attributes to the top DOM element this component creates, see https://stackoverflow.com/questions/41161088/angular2-component-host-property for an example. When I create the following in VS Code
```typescript
@Component({
  selector: 'app-my-test',
  templateUrl: './my-test.component.html',
  styleUrls: ['./my-test.component.css'],
  host: {
    style: 'color: red'
  }
})
export class MyTestComponent implements OnInit {
```
it runs well, but tslint gives the following warning:
> Use @HostBinding or
> @HostListener rather than the `host` metadata property (https://angular.io/styleguide#style-06-03)
>   (no-host-metadata-property)tslint(1)

It seems that host property should not be used anymore, use @HostBinding and @HostListener instead, see explanation see https://stackoverflow.com/questions/45172565/use-hostbindings-instead-host-in-angular-4.

Now the code looks like
```typescript
@Component({
  selector: 'app-my-test',
  templateUrl: './my-test.component.html',
  styleUrls: ['./my-test.component.css']
})
export class MyTestComponent implements OnInit {
  @HostBinding('style.color') color = 'red';
```

Notice neither of the following would work:
```typescript
@HostBinding('style') style = 'color: red';
```
```typescript
@HostBinding('style') style = { color: 'red' };
```

If we really want to apply @HostBinding to style itself, see https://stackblitz.com/edit/angular-4-hostbinding-bind-to-style-prop.
```typescript
import { DomSanitizer, SafeStyle } from '@angular/platform-browser';
```
```typescript
@HostBinding('style') style: SafeStyle 
    = this.sanitizer.bypassSecurityTrustStyle('color: red');

constructor(private sanitizer: DomSanitizer) { }
```

### Attribute Directive Syntax
```html
<p appHighlight="yellow"></p>
<p [appHighlight]="'yellow'"></p>
```
both are fine. We use the square bracket when the right side is an expression, and no square bracket is the right side is a string literal. If the second one looks a little bit unnatural, then think the following equivalent version:
```typescript
const highlight = 'yellow';
```
```html
<p [appHeightlight]="highlight"></p>
```
Then what are the right side of the following two, value or expression?
```html
<p [appChecked]="true"></p>
<p [appFontSize]="9"></p>
```
I guess we should consider them as expression, if we want to use boolean literal and integer literal, then use
```html
<p appChecked="true"></p>
<p appFontSize="9"></p>
```
i.e. for attribute directives with boolean or integer values, the square bracket becomes optional when the right size is constants, since these values are not wrap in quotes, i.e. we can right the equivalent version as follows:
```typescript
const checked = true;
const fontSize = 9;
```
```html
<p [appChecked]="checked"></p>
<p [appFontSize]="fontSize"></p>
```

### How to resolve selector conflict
Angular does not provide a way to the library user to choose the prefix for selectors introduced from an imported library, it is determined by the library author when creating the library with the {{-prefix}} parameter. Thus what happens when we import two libraries that contain the same selector? The suggestion in https://stackoverflow.com/questions/39533051/angular-2-change-component-selector is when such situation happens, wrap one of them in our own component with your own prefix.

### --save option is not needed for npm install
> As of npm 5.0.0, installed modules are added as a dependency by default, so the --save option is no longer needed. The other save options still exist and are listed in the documentation for npm install.

See https://stackoverflow.com/questions/19578796/what-is-the-save-option-for-npm-install/19578808

Also notice the shortcut for `--save-dev` is `-D`.

### Deploy to IIS

Essentially just need to run ng build then copy the output folder to IIS. But notice when we run project in Angular developement server, when you navigate from browser address bar to url within the project root url, e.g. http://localhost:4200/mytest would be redirected to http://localhost:4200/index.html. In IIS, same request would likely got 404 response. In order to make the application to behave the same as the Angular Development Server, we need to install  URL Rewrite Module, then need to config the rewrite rule in web.config. For details, see Todd Palmer, [Deploy an Angular Application to IIS](https://medium.com/angular-in-depth/deploy-an-angular-application-to-iis-60a0897742e7)

### Attach to Chrome
* close all chrome instances
* open a chrome with remote debugging enabled, which means do either one of the following:
  * (config once: Right click the Chrome shortcut, and select properties. In the "target" field, append --remote-debugging-port=9222 then) click the shortcut to open Chrome
  * in a command prompt, execute <path to chrome>/chrome.exe --remote-debugging-port=9222

Then I am able to hit 'Attach to Chrome' in VS Code and later see my breakpoints are reached. For details, see
* https://stackoverflow.com/questions/45592581/cannot-debug-in-vscode-by-attaching-to-chrome
* https://github.com/Microsoft/vscode-chrome-debug

### ng-deep
Normally we can change the styles in xxx.component.css for elements directly defined in xxx.component.html, but not the style of the elements defined in the child components. We can change that behavior by using ::ng-deep https://alligator.io/angular/styles-between-components-angular/.

For example, my app.component.html contains a nz-modal element, that element defines a modal dialog box. The header part of the box is a div of class ant-modal-header. But I can not change its background color by adding the following in app.component.css:
```css
.ant-modal-header { background-color: #2176d2; }
```
Instead I have to use
```css
::ng-deep .ant-modal-header { background-color: #2176d2; }
```
But the side affect of this approach is now every nz-modal element used in this project has a new background color of its header. If we only want to make this change for one element, we can add an id to that element:
```html
<nz-modal id="myModal" ...>
```
```css
#myModal ::ng-deep .ant-modal-header { background-color: #2176d2; }
```