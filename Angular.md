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