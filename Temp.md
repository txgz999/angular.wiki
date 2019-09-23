* the reason initial loading is slow is because many modules are loaded as eager loading, see see imports list in app.module.ts. You can consider to change to lazy loading or preloading
* auth service contains:
  * a bearer token 
  * a getToken method that returns the stored token, return null if not exist
  * a fetchToken method, with a parameter of boolean requiresNew, which returns an Observable
    * if token exists and requiresNew is false, return it
    * otherwise request a new token from server (based on ticket), return it   
  * a private behavior subject to hold userInfo, and expose it as a getUserInfo Observable 
  * a fetchUserInfo method that returns an Observable
    * if userInfo exists, return it
      * otherwise if token not exist, call fetchToken
    * if token exists, request userInfo from server
      * otherwise return null    
  * a refreshUser method, which returns an Observable<boolean>, does the following:
    * call fetchToken with requiresNew set to true
    * if token exists, request userInfo from server
    * return true if both calls are successful
    * make sure no more than one such calls are running at the same time (see https://blog.angularindepth.com/top-10-ways-to-use-interceptors-in-angular-db450f8a62d6)
  * an extenTicket method used by the idle service and the timeout montor service
  * a login method that returns an Observable<boolean>: passing the user name and password that user provides to server to authenticate. If token receives, return true, otherwise return false
* login(auth) guard:
  * in canActivate method (which returns Observable<boolean>), starts from the call to fetchUserInfo of the auth service, then pipe the result to a switchMap to check userInfo. If it is null, ask auth service to redirect user to the login page and return false. If it is not null, then return true          
  * (optionally) you make need a separate role guard to check if user have certain role, which can be set in data parameter in the router mapping (e.g. this component can be accessed only by users with this role), but that is another story
* http interceptor:
  * in the intercept method: call getToken of the auth service. If token exists clone the http request to add bearer token in header and send. Otherwise send the original request 
  * add pipe with error handling code to the http call result
    * if status code is 400, ask auth service to redirect user to the login page
    * if status code is 401, call the refreshUser. If it returns true, call getToken to get the bearer token, clone the http request to add bearer token in header then send the request again
    * optionally handle other errors that needs only a generic handling, e.g. for 500 server error just display a message on screen

The following code shows that how to use `delayWhen` to execute an observable before reaching to the subscriber.
```javascript
const asyncTask$ = timer(1000).pipe(
  tap(()=>console.log('t', Date.now()))
);

throwError(400).pipe(
  catchError(err => { 
    switch(err) {
    case 300:
       return throwError(err);
       break;
    case 400:
       return of(err).pipe(delayWhen(() => asyncTask$));
       break;
    default:
      return of(err);
    }
  })
).subscribe(value=> {
   console.log('s', value, Date.now());
}, err => {
  console.log('err', err, Date.now())
});
```


 