### Routing
A component can be invoked through a custom tag defined as its selector. For example, in the following code, since the selector for comp1Component is app-comp1 (defined in comp1.component.ts):
```javascript
@Component({
  selector: 'app-comp1',
  templateUrl: './comp1.component.html',
  styleUrls: ['./comp1.component.css']
})
export class Comp1Component implements OnInit {
```
we can use it in AppComponent, which is defined in app.component.ts, as follows (adds in app.component.html):
```html
<app-comp1></app-comp1>
```
Then we can see that the content defined in comp1.component.html appears on screen when navigating to http://localhost:4200. We can also use the custom tag `app-comp1` in another component, which in turn used by AppComponent.

We cannot navigate to this component directly, e.g. http://localhost:4200/app-comp1 or http://localhost:4200/comp1 takes us to no where. Actually wherever we navigate to any path in http://localhost:4200, e.g. http://localhost:4200/xyz, the content appears just like we navigate to http://localhost:4200/. I guess that is a behavior of Angular Development Server. But anyway, we cannot navigate to a component directly.

Routing provides the second way to invoke the component. If we include the following in app.component.html:
```html
<router-outlet></router-outlet>
```
and in routing setting, map a url path to a component, e.g. having the following in app-routing.module.ts:
```javascript
const routes: Routes = [
    { path: 'comp1', component: Comp1Component }
];
```
then when we navigate to localhost:4200/comp1, the screen displays the content defined in app.component.html, with the placeholder `router-outlet` shows the content defined in comp1.component.html. 在这里 outlet 是出口的意思。

When we navigate to http://localhost:4200/comp1, would browser send requests to web server to get content? It depends. Say the browser currently displays the page http://localhost:4200
* if we navigate to http://localhost:4200/comp1 from the address bar, then requests to server would be sent, although most of responses would be 302 Not Modified
* if that page has a normal hyperlink `<a href="/comp1">Go to Component 1</a>`, then clicking it would generate requests to server
* if that page has a routerLink: `<a routerLink="/comp1">Go to Component 1</a>`, then clicking it would not generate any request to server

Routerlink is not a regular hyperlink, the html code it generates looks like the following:
```html
<a _ngcontent-bil-c0="" routerlink="/comp1" ng-reflect-router-link="/comp1" 
  href="/comp1">Go to Component 1</a>
``` 
 
### Two Ways of Using Routing
Setup:
* install @angular/router:
```cmd
npm install --save @angular/router
```
* create router mapping in app.module.ts:
```javascript
import { RouterModule } from '@angular/router'; 
```
```javascript
imports: [  
    RouterModule.forRoot([
        { path: 'comp1', component: Comp1Component },
        { path: 'comp2', component: Comp2Component },
        { path: 'comp3', component: Comp3Component }
    ]), 
    ... 
]
```
* in app.component.html:
```html
<a routerLink="/comp2">Go to Component 2</a>
```
```html
<router-outlet></router-outlet>
```

Alternatively if we create the Angular project using ng-cli and choose the option to add routing support, then a separate file app-routing.module.ts would be created, then the routing mapping can be set there.

Notice that when we go to a path defined in the route mapping: say http://localhost:4200/comp1, the screen does not just display the content defined in comp1.component.html, instead it displays the content defined in app.component.html, with the content defined in comp1.component.html appears in the area marked by `router-outlet`.

> The router loads the component into the outlet.

We can also do the navigation in code, which requires some setup:
* add to comp2.component.ts:
```javascript
import {Router} from "@angular/router";
```
```javascript
constructor(private router: Router) {}
navigateToComp3() { this.router.navigate(['/comp3']); }
```
* add to comp2.component.html:
```html
<a (click)="navigateToComp3()">Go to Component 3</a>
```

Every component corresponds to a custom tag, but not every component maps to a url path in routing. only those top-level component containers would be mapped.

### Guard

We can add one or several checking to decide if we want to allow a user to navigate to the component, where the navigation can be from the address bar, or through hyperlink, or through routerlink. But these checking don’t apply to the situation that the component is used through custom tag. To add these checking, we need to introduce the so-called guard class, which should implement the `CanActivate` interface.
```javascript
// in the routes setting
{ path: 'comp3', component: Comp3Component, canActivate: [AuthGuardService] }
```
```javascript
@Injectable({
  providedIn: 'root'
})
export class AuthGuardService implements CanActivate {
  canActivate(): boolean {
    return false;
  }
}
```
whether user can navigate to the component depends on if the `canActivate` method of the guard returns true. Often the application needs to contact server in order to make this decision. Then this method can return an `Observable<bool>` instead of `boolean`, and the app would wait until the observable completes to navigate to the component:
```javascript
canActivate(): Observable<boolean> {
  return timer(5000).pipe(  // imagine here we instead making a http call to server
    map(() => false)
  );
}
```
Sometime we can make a decision immediately in some situation but have to contact server in some other situation, then we can simply make the method to return `boolean | Observable<boolean>`.
```javascript
canActivate(): boolean | Observable<boolean> {
  if (this.authservice.token) {
    return true;    
  }  
  else {
    return this.authservice.refreshtoken().pipe(
      map( () => true ),
      catchError( err => of(false) )
    );
  }
}
```
see the discussion in https://stackoverflow.com/questions/37948068/angular-2-routing-canactivate-work-with-observable.

Notice the guard runs when user try to navigate to the component (e.g. clicking the link). It does not run when the page shows a link to this component. If we want to hide the link when the component is not accessible, see the discussion in https://stackoverflow.com/questions/38976109/hide-a-routerlink-if-its-associated-route-cannot-be-activated.

Often the decision of if a user can navigate to a component is not just based on if the user is authenticated or not, but is also based the roles that user has. In that situation, we can introduce a RoleGuard and pass the roles to check as data to the guard for individual component, see example in https://medium.com/@ryanchenkie_40935/angular-authentication-using-route-guards-bf7a4ca13ae3.

### Route Guard vs Http Interceptor

We often use both guard and interceptor, and both can be used for secure the application, then how do we properly divide their duty? 
* first of all, we would introduce a service as a backbone to support both of them, so these two objects can be the first tier with handling user actions as their main duties. We call this service auth service
* user identity consists of two levels: at the lower level, there is a bearer token that identifies the user. It is encrypted and client side cannot decipher it’s content. Then there is a higher level userdata which contains username and roles
* only auth service knows both levels of user identity, and how to contact server to get them (e.g. how to request server to generate token from submitted username and password, how to request server to generate token from forms authentication ticket), it should contain the following methods:
  * ensureUser: if no token, request server to generate one from ticket; then if no userdata, request server to retrieve userdata from token. Finally return token and userdata
  * refreshUser: abandon the current token and userdata if exist, then call ensureUser to return new data
  * redirectToLogin: take user to the login page
* the guard only knows about the userdata (e.g. auth guard cares only username, Role guard cares only roles).  Every time it is invoked, it asks auth service to ensure userdata first. If userdata is missing or not meet the requirement, return false to prevent user entering the route
* the interceptor also calls the auth service to ensure userdata, then add the bearer token to the auth header
* the interceptor may include a retry attempt 
* the interceptor also handles response error. 
  * If the response status is 400, which means user is not authenticated, ask the auth service to take user to the login page 
  * If the response status is 401, which means the token is not valid, call auth service to refresh user, then try to send the original request one more time
  * If the response code is 404, which means client sends a request to a nonexistent endpoint, may take user to home page
  * If the response code is 500, which means if is a server side error, take user to a error message page or directly show user the error

### PathMatch
```javascript
  { path: 'comp3', component: Comp3Component, pathMatch: "prefix" },
  { path: 'comp4', component: Comp4Component, pathMatch: "full" },
```
Cannot figure out the difference between full and prefix in pathMatch value. Probably a bug exists currently, see https://github.com/angular/angular/issues/10592.
   
### Resources
* Ryan Chenkie, [Angular Authentication: Using Route Guards](https://medium.com/@ryanchenkie_40935/angular-authentication-using-route-guards-bf7a4ca13ae3)
* [Defining Child Routes](https://angular-2-training-book.rangle.io/routing/child_routes)
* https://stackoverflow.com/questions/48208127/how-to-navigate-to-a-new-page-using-angular-2
* https://stackoverflow.com/questions/47133610/angular-4-manual-redirect-to-route