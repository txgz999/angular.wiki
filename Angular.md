##### HttpClient

One place we would use Rxjs is making calls to backend services using `HttpClient`. The reason is such calls returns `Observable`, see https://angular.io/guide/http. This kind of observable might not be a typical observable we may imagine. When we play with Rxjs and create observables there, those observables might emit values from time to time, such as observable of click event, but http calls return data only once. This kind of behavior is still considered as observable, because we don’t know when data would come.

Another thing to remember is when ever we use `HttpClient`, we have to keep the subscription, then unsubscribe it at OnDestroy handler. Can we just unsubscribe when the call finishes? We can’t because user might navigate to another page before getting the call to `HttpClient` finishes. So if we unsubscribe when the call finishes, it might never be called.

##### DI
* https://angular.io/guide/dependency-injection
> Injectors are inherited, which means that if a given injector can't resolve a dependency, it asks the parent injector to resolve it. A component can get services from its own injector, from the injectors of its component ancestors, from the injector of its parent NgModule, or from the root injector.
>
> Services are singletons within the scope of an injector. That is, there is at most one instance of a service in a given injector.

##### View
* Max Koretskyi, [Exploring Angular DOM manipulation techniques using ViewContainerRef](https://indepth.dev/exploring-angular-dom-manipulation-techniques-using-viewcontainerref/) Good article that explains how to create host view and embedded view and how to insert them into view container
* Lokesh Sardana, [Understanding DOM manipulation in Angular](https://medium.com/@sardanalokesh/understanding-dom-manipulation-in-angular-2b0016a4ee5d)
* Netanel Basal, 
  * [Understanding ViewContainerRef in Angular 2](https://netbasal.com/angular-2-understanding-viewcontainerref-acc183f3b682)
  * [Understanding ViewChildren, ContentChildren, and QueryList in Angular](https://netbasal.com/angular-2-understanding-viewcontainerref-acc183f3b682)
> The QueryList is initialized only before the ngAfterContentInit lifecycle hook, therefore, is available only from this point
* [Navigate the component tree with DI](https://angular.io/guide/dependency-injection-navtree)

##### View Child
* [Using ViewChild in Angular to Access a Child Component, Directive or DOM Element](https://helpezee.wordpress.com/2019/11/02/using-viewchild-in-angular-to-access-a-child-component-directive-or-dom-element/)
* [Get reference to a directive used in a component](https://stackoverflow.com/questions/36345618/get-reference-to-a-directive-used-in-a-component)
* https://blog.angular-university.io/angular-viewchild/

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
Angular does not provide a way to the library user to choose the prefix for selectors introduced from an imported library, it is determined by the library author when creating the library with the `-prefix` parameter. Thus what happens when we import two libraries that contain the same selector? The suggestion in https://stackoverflow.com/questions/39533051/angular-2-change-component-selector is when such situation happens, wrap one of them in our own component with our own selector in a separate module, then import that module to the main module.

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