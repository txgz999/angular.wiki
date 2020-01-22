* Will Taylor, [A complete guide to Angular libraries](https://willtaylor.blog/complete-guide-to-angular-libraries/)
* `t***9**/F***2020#S*******`

### Basic Steps to Create and Use a Angular Library

1) create an angular library for shared components, from any parent folder
*  `ng new my-workspace --create-application=false`
*  `cd my-workspace`
*  `ng generate library my-lib`
*  `ng build`
*  `cd dist/my-lib`
*  `npm link`

2) create an angular application that consumes the library, from any parent folder
*  `ng new my-test`
*  `npm link my-lib`
*  modify app.module.ts to import my-lib module
```javascript
import { MyLibModule  } from 'my-lib';

@NgModule({
   ...
  imports: [
    ... 
    MyLibModule
  ],
```
*  modify app.component.html to use the component defined in my-lib:
```html
<lib-my-lib></lib-my-lib>
```

3) publish the angular application to IIS
*  `ng build --base-href="/my-test/" --prod`
*  create a virtual directory in IIS, my-test, pointing to the build destination folder: my-test/dist/my-test
*  add url rewrite rule
*  then we can access the site via `http://localhost/my-test`

