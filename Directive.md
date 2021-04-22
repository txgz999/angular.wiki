* https://angular.io/api/core/Directive

There are three types of directives in Angular:
* Attribute Directives: change the appearance and behavior of the host element
* Structural Directives: use host element as template to populate DOM tree
* Components: fill host element with own template

##### Attribute Directive

An attribute directive changes the appearance and behavior of the element it applies to:
```typescript
@Directive({
  selector: '[appRed]'
})
export class RedDirective {
  constructor(el: ElementRef) { 
    el.nativeElement.style.color = 'red';
  }
}
``` 
This directive can be applied to elements like the following:
```html
<p appRed>Hello World</p>
```
and make its text to appear in red. We call the element that the directive applies to the **host** (or host DOM element) of the directive.

Notice that the selector does not need to be unique, there can be multiple directives that apply to the same element. The selector of a directive can be either an attribute name or a tag name like the following
```typescript
@Directive({
  selector: 'p'
})
export class RedDirective {
  constructor(el: ElementRef) { 
    el.nativeElement.style.color = 'red';
  }
}
``` 
When the selector of the directive is a tag name, there is no need to alter template for applying this directive, and we cannot detect the existence of the directive by inspecting the element template:
```html
<p>Hello World</p>
```

`NgForm` directive is such an example, it applies to every form element, except those having the `ngNoForm` attribute, as soon as we import `NgFormModule` in the app module since its selector is
```typescript
@Directive({
  aselector: 'form:not([ngNoForm]):not([formGroup]),ngForm,ng-form,[ngForm]',
})
```

Selector can contain more than one items, and each item can contain both tag and attribute names, for example
```typescript
  selector: 'h3[appRed][appBold], h4'
```
This directive would be applied to the following elements
```html
<h3 appRed appBold>Hello</h3>
<h4>World</h4>
```
but not to
```html
<h3>Hello</h3>
<h3 appRed>Hello</h3>
```
For more details, see https://netbasal.com/angular-directive-selectors-can-do-more-than-you-think-7aefa4e6f30. According to https://angular.io/api/core/Directive, the selector supports CSS selector, although it seems to me it does not support CSS selectors like `div span[appColor]`.

The example above can be implemented using `Renderer2` class as well, which is the recommended approach, see https://www.digitalocean.com/community/tutorials/angular-using-renderer2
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
```html
<span>Bacon Test</span>
```
Notice that the text 'bacon' is added before the element original text. The reason is 'bacon' is added at constructor and at that time the element has no child. If we want the 'bacon' to appear after the child sub-node (Bacon Test), call the same code in `ngOnInit`:
```typescript
@Directive({
  selector: '[appBacon]'
})
export class BaconDirective implements OnInit {
  constructor(private el: ElementRef, private renderer: Renderer2) {}

  ngOnInit(): void { 
    const bacon = this.renderer.createText('🥓🥓🥓 ');
    this.renderer.appendChild(this.el.nativeElement, bacon);
  }
}
```
For more explanation, see https://stackoverflow.com/questions/56957907/how-to-append-after-last-child-element-with-angular-renderer2.

Consider the situation when the selector is a custom tag name like app-comp1, then this directive fills the inside of this tag with DOM elements created in the constructor. Therefore directives just like components can alter DOM tree. The difference is components know how to convert a template string to DOM element creation calls using `Renderer2`, similar to the code in this example. I will elaborate this comparison more later.

Often we have the need to take some parameters when applying directive. We can set that either on different attributes of the host, or on the selector attribute. An attribute directive can access host attribute values:
```html
<p appColor color='Green'>Hello World</p>
```
```typescript
@Directive({
  selector: '[appColor]'
})
export class ColorDirective implements OnInit {
  @Input() color;

  constructor(private el: ElementRef, private renderer: Renderer2) { }

  ngOnInit(): void {
    this.renderer.setStyle(this.el.nativeElement, 'color', this.color);
  }  
}
```
Notice the value of the property decorated by `Input` would not be available when the constructor is called, and therefore we access it in `ngOnInit`. We can also supply a value to the attribute specified in the directive selector:
```html
<p appColor='Green'>Hello World</p>
```
```typescript
@Directive({
  selector: '[appColor]'
})
export class ColorDirective implements OnInit {
  @Input() appColor;

  constructor(private el: ElementRef, private renderer: Renderer2) {}

  ngOnInit(): void {
    this.renderer.setStyle(this.el.nativeElement, 'color', this.appColor);
  }
}
```

The `Input` decorator maps host attribute value to directive property value. These two names don't have to be the same. We can map them as follows:
```typescript
@Input('color') color2;
```
 
The `Input` decorator can also be applied to a property:
```typescript
color2: string;

@Input()
set color(value: string) {
  this.color2 = value;
}
```

The `Input` decorator passes data from host to directive. There is also a `HostBinding` decorator that is like the opposite of the `Input` decorator. It binds host attribute value to directive property value. In other words, it passes data from directive to host, i.e. it maps the directive property value to host attribute value. For example, the following directive makes every hyperlink to be opened in new window:
```typescript
@Directive({
  selector: 'a'
})
export class TargetDirective {
  @HostBinding()
  target = '_blank';
}
```

Just like `HostBinding` that provides attribute value to the host from directive, there is also a `HosterListener` decorator that provides event handler to host from directive. The following example comes from https://itnext.io/using-renderer2-in-angular-8f80da6756f8:
```typescript
@Directive({
  selector: '[appAnimate]'
})
export class AnimateDirective {
  constructor(private el: ElementRef, private renderer: Renderer2) { }

  @HostListener('click')
  ChangeColor() {
    let randomColor = "#"+((1<<24)*Math.random()|0).toString(16);
    this.renderer.setStyle(this.el.nativeElement, 'color', randomColor);
  }
}
```
Notice the name of the method that `HostListener` applies to is not referred anywhere, the important thing is this method is called when the host event happens.

`ngModel` is the keyword used for two-way data binding:
```html
<input type="text" [(ngModel)]="val" />
```
```typescript
val; // in the component definition
```
The strange `[()]` syntax is called banana in a box (see https://medium.com/@ofirrifo/custom-angular-component-using-two-way-data-binding-aka-banana-in-a-box-syntax-9eb06b8cfb09), and is a shortcut of
```html
<input type="text" [ngModel]="val" (ngModelChange)="val=$event" />
```
Behind this syntax is a directive named [`ngModel`](https://angular.io/api/forms/NgModel). In the following, I create a mimic of this directive:
```typescript
@Directive({
  selector: 'input[myModel]'
})
export class MyModelDirective { 
  @Input()
  set myModel(value: string) {
    this.elementRef.nativeElement.value = value;
  }

  @Output()
  myModelChange = new EventEmitter();

  @HostListener('input')
  input() {
    this.myModelChange.emit(this.elementRef.nativeElement.value);
  }

  constructor(private elementRef: ElementRef) {} 
}
```
```html
<input type="text" [(myModel)]="test" /> {{test}}<br>
<input type="text" [myModel]="test2" (myModelChange)="test2=$event" /> {{test2}}
```
```typescript
// in the component definition
test; 
test2;
```

Attribute directives can be used not only adding DOM elements, but also adding components. For example, it is really boring to add Material paginator in components, then associate it with a Material table in code. Instead we can make a Material table to have paginator automatically by adding a directive:
```typescript
@Directive({
  selector: '[mat-table]'
})
export class PagedDirective implements AfterViewInit {
  constructor(
    private factory: ComponentFactoryResolver,
    private vcRef: ViewContainerRef,
    private table: MatTable<any>
  ) { }

  ngAfterViewInit(): void {
    setTimeout(() => {
      if (this.table.dataSource instanceof MatTableDataSource) {
        if (!this.table.dataSource.paginator) {
          const factory = this.factory.resolveComponentFactory(MatPaginator);
          const pager = this.vcRef.createComponent(factory);
          pager.instance.pageSize = 5;
          pager.instance.showFirstLastButtons = true;
          this.table.dataSource.paginator = pager.instance;
          this.vcRef.insert(pager.hostView);
        }
      }
    }, 0);
  }
}
```

##### Structural Directive
Structural directives add or remove elements in DOM. Their names always start with an asterisk prefix, e.g. *ngIf.

The following example provides something similar to `ngIf`, found in https://www.freecodecamp.org/news/angular-directives-learn-how-to-use-or-create-custom-directives-in-angular-c9b133c24442/:
```typescript
@Directive({
  selector: '[appShow]'
})
export class ShowDirective {
  constructor(private vc: ViewContainerRef, private tr: TemplateRef<any>) { }

  @Input() 
  set appShow(condition: boolean) {
    if (condition) {
      this.vc.createEmbeddedView(this.tr);
    }
    else {
      this.vc.clear();
    }
  }
}
```
```html
<p *appShow="false">Test My If</p>
```

The asterisk makes the directive an structural directive. If we create an empty attribute directive and apply it to an element, that element is rendered as if the directive does not exist. But it we create an empty structural directive and apply it to an element, that element would not render anything. The reason is the element becomes a template when the structural directive applies to it, so the directive decides how to render it. The asterisk is mandatory, if we use the example above without the asterisk, we would get an error "No provider for TemplateRef".

The following vanilla structural directive would render the element as if the directive does not exist.
```typescript
@Directive({
  selector: '[appNoChange]'
})
export class NoChangeDirective implements OnInit {
  constructor(private vcRef: ViewContainerRef, private tRef: TemplateRef<any>) { }

  ngOnInit() {
    this.vcRef.createEmbeddedView(this.tRef);
  }
}
```

The following code shows how to create a structural directive that mimics [*ngForOf](https://angular.io/api/common/NgForOf), from Adrian Fâciu, [Creating structural directives in Angular](https://medium.com/@adrianfaciu/creating-structural-directives-in-angular-ff17211c7b28):
```typescript
@Directive({
  selector: '[appLoop]'
})
export class LoopDirective implements OnChanges {
  constructor(private vc: ViewContainerRef, private tr: TemplateRef<any>) { }
  
  @Input() appLoopOf: Array<any>;

  ngOnChanges() {
    this.vc.clear();
    this.appLoopOf.forEach((value, index)  => {
      this.vc.createEmbeddedView(this.tr, { 
        $implicit: value,
        index: index
      });
    });
  }
}
```
```html
<div *appLoop="let n of [1,2,3,1,2]; let i=index">Test {{n}} - {{i}}</div>
```

##### Component vs Directive
Let's continue our discussion regarding the similarity between directive and component. Let's create a 'bacon' directive:
```typescript
@Directive({
  selector: 'app-bacon'
})
export class BaconDirective {
  constructor(private el: ElementRef, private renderer: Renderer2) { 
    const div = this.renderer.createElement('div');
    this.renderer.appendChild(this.el.nativeElement, div);
    const bacon = this.renderer.createText('🥓🥓🥓');
    this.renderer.appendChild(div, bacon);
  }
}
```
```html
<app-bacon></app-bacon>
```

Next we create a component that does basically the same thing:
```typescript
@Component({
  selector: 'app-bacon',
  template: '<div>🥓🥓🥓</div>'
})
export class BaconComponent {}
```

One big difference between this two approaches is `Renderer2` does not initiate components and directives that apply to elements it creates. So if we create a custom element say with `app-comp1` tag this way, it just render nothing even when there exists a component that applies to this tag name. Similarly if we create a html element this way, those directives that suppose to apply to this element, say set font color, would do nothing. For details, see https://stackoverflow.com/questions/54453661/angular-6-renderer-2-rendering-custom-components-using-renderer2-is-not-work. That being that, we can create component dynamically using directive and then add it to the DOM tree, as explained in https://stackoverflow.com/questions/38093727/angular2-insert-a-dynamic-component-as-child-of-a-container-in-the-dom:
```typescript
// Assume there is a component Comp2Component with selector app-comp2
@Directive({
  selector: 'app-comp1'
})
export class D1Directive implements AfterViewInit{
  constructor(private elementRef: ElementRef, private renderer: Renderer2,
    private vcRef: ViewContainerRef, private cfResolver: ComponentFactoryResolver) { }
   
  ngAfterViewInit(): void {
    // wrong way
    const child = this.renderer.createElement("app-comp2");
    this.renderer.appendChild(this.elementRef.nativeElement, child);

    // right way
    const factory = this.cfResolver.resolveComponentFactory(Comp2Component);
    const comp2 = this.vcRef.createComponent(factory);
    this.renderer.appendChild(this.elementRef.nativeElement, comp2.location.nativeElement);
    // elementRef.nativeElement and vcRef.element.nativeElement refer to the same object
    const comp2a = this.vcRef.createComponent(factory);
    this.renderer.appendChild(this.vcRef.element.nativeElement, comp2a.location.nativeElement);
  }  
}
// Notice that we need to add Comp2Component to the `entryComponents` list for CLI version older than 10
// If there are directives apply to app-comp2, their instances are created automatically
```

Just like directives, the selector of components can be either tag name or attribute name. It is possible that there are multiple components and directives match one DOM node via their selectors. Angular requires each DOM node can be matched by only one component. For example, if the selector of first component is `app-comp1` and the one of the second component is `[test]`. Then the following node is not allowed
```html
<app-comp1 test></app-comp1>
```
Otherwise we would get an runtime error: `Multiple components match node with tagname app-comp1`. Most often the selector of components is tag name, thus the error above would not appear as long as the selector of each component is a distinct tag name.

It is possible a DOM node matches with one component and several directives. Within one component/directive, we are able to find other component/directives that match the same node via DI, see https://stackoverflow.com/questions/46014761/how-to-access-host-component-from-directive. For example, we can have the following two directives 
```typescript
@Directive({
  selector: 'app-comp1'
})
export class D1Directive {
  constructor(cc: Comp1Component, d2: D2Directive, el: ElementRef, renderer: Renderer2) { 
    cc.sayHello('D1');
    d1.sayHello('D1');
  }

  sayHello(s) {
    console.log('D1 say hello to ' + s);
  }
}
```
```typescript
@Directive({
  selector: 'app-comp1'
})
export class D2Directive {
  constructor(el: ElementRef, renderer: Renderer2) { 
    renderer.setStyle(el.nativeElement, 'border', '1px solid red');
  }

  sayHello(s) {
    console.log('D2 say hello to ' + s);
  }
}
```
and a component
```typescript
@Component({
  selector: 'app-comp1',
  templateUrl: './comp1.component.html',
  styleUrls: ['./comp1.component.css']
})
export class Comp1Component {
  constructor(d2: D2Directive) { 
    d2.sayHello('C');
  }

  sayHello(s) {
    console.log('C say hello to ' + s);
  }
}
```
But we cannot have circular reference, since there is already a reference to `Comp1Component` in `D1Directive`, there cannot be a reference to `D1Directive` in `Comp1Component`, otherwise we would get an error: `Circular dep for Comp1Component`. That is understandable since reference requires import of the referenced class. If there is a circular reference then the import would become endless.

Two things to notice: firstly the DI used in the constructor of a component/directive finds not only those component/directive instances that apply to the host of this component/directive instance, but also those that apply to its parents in the DOM tree (e.g. the host is in a div and that directive applies to that div). If we want to find only those that apply to the current host, add the `Self` decorator:
```typescript
  constructor(@Self() d2: D2Directive) { 
``` 
Secondly, if the component/directive instance we ask DI to find does not exist, an error would occur at runtime. Therefore in the situation that we don't know if the component/directive instance exists, we better add an `Optional` decorator to it, then no error occurs and the parameter value would be null:
```typescript
  constructor(@Optional() d2: D2Directive) { 
``` 

An example in https://angular.io/api/core/HostBinding shows how to create a custom directive that references Angular’s [`NgModel`](https://angular.io/api/forms/NgModel) directive. It adds some CSS class to the host element based on properties of `NgModel`. In a way it behaves like an extension to `NgModel`.

Most often, components match element tag name and directives match attribute name, and also often each component has its dedicated element tag name. But these are just conventions. It is possible components match attribute name and directive match element tag name. Since element matching is based on selector of components/directives, it is easy to understand components and directives are in the same position when applying to a DOM element. We saw the use of `HostBinding` and `HostListener` for directives before, these decorators can also be used for components, since the element that components/directives apply to is the host to both the components and the directives. 

`HostBinding` and `HostListener` can be used for custom attributes and events. In the following, I create a component that emit an custom event when user enter a number (not every time, only when the text first becomes a number each time)
```typescript
@Component({
  selector: 'app-comp1',
  template: `
    Enter a number:
    <input type="text" [(ngModel)]="value" (keyup)="check()" />
    {{message}}
  `
})
export class Comp1Component {
  @Output() 
  Yes = new EventEmitter();

  value = '';
  message = '';

  check() {
    let message = this.isNumber(this.value)?"Yes":"No";    
    if (this.message != message) {
        if (message=="Yes") this.Yes.emit();
        this.message = message;
    }
  }

  isNumber(mystring:string): boolean { 
    var matches = mystring.match(/^\d+$/g)
    return (matches != null);
  } 
}
``` 
Then I have a directive that applies to the same host, and listens to this custom event:
```typescript
@Directive({
  selector: 'app-comp1'
})
export class D1Directive {
  @HostListener('Yes')
  Yes() { console.log ('Check Passed'); }
}
```

##### Terminology
We call the following a DOM element, where `t` is called a tag,  and `a` is called an attribute.
```html
<t a='1' />
```
If the tag `t` is a native html tag (e.g. div), then we call this DOM element a html element.

Sometimes we might call that `a` a directive, which is wrong. It is just an attribute. It changes the rendering of the element only if there is a directive whose selector matches this attribute. We cannot tell the name of the directive from the element markup, and we cannot even tell if such a directive exists from that. The directive is a function defined else where, it is applied to selected elements based on the criteria set in its selector.

##### Resources
* Christian Janker, [Having fun with Structural Directives in Angular](https://medium.com/angular-in-depth/having-fun-with-structural-directives-in-angular-69b4d229ad93)
* Max Koretskyi, [Exploring Angular DOM manipulation techniques using ViewContainerRef](https://indepth.dev/exploring-angular-dom-manipulation-techniques-using-viewcontainerref/)
* Prateek Mishra, [Everything you need to know about ng-template, ng-content, ng-container, and *ngTemplateOutlet in Angular](https://www.freecodecamp.org/news/everything-you-need-to-know-about-ng-template-ng-content-ng-container-and-ngtemplateoutlet-4b7b51223691)