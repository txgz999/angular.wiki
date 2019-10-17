Assume the server side is protected by OAuth2 Authorization Server and Resource Server:
* as an Authorization Server, it contains a token endpoint
  * when no userID or password is passed to it, it tries to get userID from the forms authentication ticket
    * if found, create new token
    * if not found, return 400 (Bad Request) error
  * when username and password are password to it, it verifies the correctness of them
    * if correct, create new token
    * if incorrect, return 400 (Bad Request) error
* as an Resource Server, if the token passed to server is incorrect or expired, return 401 (Unauthorized) error
* as a web api site, most of the resource endpoints are protected by a custom authorize attribute, which returns 403 (Forbidden) error if either token or forms authentication ticket does not exist

Next let us consider the Angular side features. How do we properly divide the duties of auth service, login guard, and http interceptor? Auth service, as a service, provides backbone to the login guard and http interceptor, thus it should do as much work as possible, so it make the other two dedicate to the work they are intend to do. Between login guard and http interceptor, login guard is a higher-level of concept, therefore it should only concern of user info (e.g. userID, roles) not token, whereas http interceptor should concern token only.

##### 1. auth service contains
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
* an extendTicket method used by the idle service and the timeout monitor service
* a login method that returns an Observable<boolean>: passing the user name and password that user provides to server to authenticate. If token receives, return true, otherwise return false

##### 2. login guard (auth guard)
* in the CanActivate method (which returns Observable<boolean>), starts from the call to fetchUserInfo of the auth service, then pipe the result to a switchMap to check userInfo. If it is null, ask auth service to redirect user to the login page and return false. If it is not null, then return true          
* (optionally) we may need a separate role guard to check if user have certain role, which can be set in data parameter in the router mapping (e.g. this component can be accessed only by users with this role), but that is another story

##### 3. http interceptor
* in the intercept method: call getToken of the auth service. If token exists clone the http request to add bearer token in header and send. Otherwise send the original request 
* add pipe with error handling code to the http call result
  * if status code is 400, ask auth service to redirect user to the login page
  * if status code is 401, call the refreshUser. If it returns true, call getToken to get the bearer token, clone the http request to add bearer token in header then send the request again
  * optionally handle other errors that needs only a generic handling, e.g. for 403 (Forbidden) error and 500 server error just display a message on screen

