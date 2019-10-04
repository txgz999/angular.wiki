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