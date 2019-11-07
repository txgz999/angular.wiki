Assume the server side is protected by OAuth2 Authorization Server and Resource Server:
* as an Authorization Server, it contains a token endpoint
  * when no userID or password is passed to it, it tries to get userID from the forms authentication ticket
    * if found, create new token
    * if not found, return 400 (Bad Request) error
  * when userID and password are password to it, it verifies the correctness of them
    * if correct, create new token
    * if incorrect, return 400 (Bad Request) error
* as an Resource Server, if the token passed to server is incorrect or expired, return 401 (Unauthorized) error
* as a web api site, most of the resource endpoints are protected by a custom authorize attribute, which returns 403 (Forbidden) error if either token or forms authentication ticket is missing or is invalid

Next let us consider the Angular side features. How do we properly divide the duties of auth service, login guard, and http interceptor? Auth service, as a service, provides backbone to the login guard and http interceptor (as well as other entities such as the head component, the login component, the idle service, and the timeout monitor service), thus it should do as much work as possible (e.g. holds token and user info such as userID and roles, get them from server), so the other two can dedicate to the work they are responsible to do. Between login guard and http interceptor, login guard is a higher-level concept, therefore it should only concern of user info not token.

##### 1. auth service contains
* a private bearer token, and expose it via a getToken method
* a private behavior subject to hold userInfo, and expose it as a getUserInfo Observable 
* a private refreshToken method that requests a new token from server and updates the stored token
* a private refreshUserInfo method that requests user info from server, updates the userInfo subject
* a private refreshUser method, which returns an Observable<boolean>, does the following:
  * request token from server (by calling refreshToken)
  * if token is returned from server, request userInfo from server (by calling refreshUserInfo)
  * return true if both calls are successful
  * make sure no more than one such calls are running at the same time (see https://blog.angularindepth.com/top-10-ways-to-use-interceptors-in-angular-db450f8a62d6)
* a public fetchToken method: return stored token if exists, otherwise request a new token and new user info from server and return the new token (i.e. fetchToken = getToken + refreshUser + getToken)  
* a public fetchUserInfo method: return stored user info if exists, otherwise request a new token and new user info from server and return the new user info (i.e. fetchUserInfo = getUserInfo + refreshUser + getUserInfo)
* a public extendTicket method used by the idle service and the timeout monitor service
* a public login method that returns an Observable<boolean>: passing the user name and password that user provides to server to authenticate. If token receives, return true, otherwise return false
* a public logout method that clears stored token and user info, and calls the signout endpoint on the server

##### 2. login guard (auth guard)
* in the canActivate method (which returns Observable<boolean>), starts from the call to fetchUserInfo of the auth service, then pipe the result to a switchMap to check userInfo. If it is null, ask auth service to redirect user to the login page and return false. If it is not null, then return true          
* (optionally) we may need a separate role guard to check if user have certain role, which can be set in data parameter in the router mapping (e.g. this component can be accessed only by users with this role), but that is another story

##### 3. http interceptor
* in the intercept method: call getToken of the auth service. If token exists clone the http request to add bearer token in header and send. Otherwise send the original request 
* add pipe with error handling code to the http call result
  * if status code is 400, ask auth service to redirect user to the login page
  * if status code is 401, call the refreshUser. If it returns true, call getToken to get the bearer token, clone the http request to add bearer token in header then send the request again
  * optionally handle other errors that needs only a generic handling, e.g. for 403 (Forbidden) error and 500 server error just display a message on screen

##### 4. head component
* subscribe to the getUserInfo Observable of the auth service, and display the user name
* provide logout link which calls the logout method of the auth service

##### 5. login component
* provide form for user to submit userID and password, then call the login method of the auth service. If it returns true, redirect user to the home page  

##### Diagrams
* class diagram (switch to neato engine)

https://dreampuf.github.io/GraphvizOnline/#digraph%20G%20%7B%0A%0Anode%5Bshape%3Drecord%5D%3B%0A%0AhttpInterceptor%20%5B%0A%20%20%20%20pos%3D%220%2C6!%22%2C%0A%20%20%20%20label%3D%22%7B%3CInterceptor%3EInterceptor%7C%3Ce401%3Eerror%20401%7C%3Ce400%3Eerror%20400%7D%22%0A%20%20%20%20%5D%3B%0A%20%20%20%20%0AloginGuard%20%5B%0A%20%20%20%20pos%3D%220%2C5!%22%2C%0A%20%20%20%20label%3D%22%7BLogin%20Guard%7C%3CcanActivate%3EcanActivate%7D%22%0A%20%20%20%20%5D%3B%0A%20%20%20%20%0AheadComponent%20%5B%0A%20%20%20%20pos%3D%220%2C4!%22%0A%20%20%20%20label%3D%22%7BHead%20Component%7C%3CuserName%3EuserName%7C%3Clogout%3Elogout%7D%22%0A%20%20%20%20%5D%3B%0A%20%20%20%20%0AloginComponent%20%5B%0A%20%20%20%20pos%3D%220%2C3!%22%0A%20%20%20%20label%3D%22%7BLogin%20Component%7C%3CsubmitForm%3EsubmitForm%7D%22%0A%20%20%20%20%5D%3B%0A%20%20%20%20%0AauthService%20%5B%0A%20%20%20%20pos%3D%224%2C4.5!%22%2C%0A%20%20%20%20label%3D%22%7BAuth%20Service%0A%20%20%20%20%7C%3CgetToken%3EgetToken%0A%20%20%20%20%7C%3CgetUserInfo%3EgetUserInfo%0A%20%20%20%20%7C%3CfetchToken%3EfetchToken%0A%20%20%20%20%7C%3CfetchUserInfo%3EfetchUserInfo%0A%20%20%20%20%7C%3CredirectToLogin%3EredirectToLogin%0A%20%20%20%20%7C%3Clogin%3Elogin%0A%20%20%20%20%7C%3Clogout%3Elogout%0A%20%20%20%20%7D%22%5D%3B%0A%0AloginComponent%3AsubmitForm-%3EauthService%3Alogin%3B%0A%0AheadComponent%3AuserName-%3EauthService%3AgetUserInfo%3B%0AheadComponent%3Alogout-%3EauthService%3Alogout%3B%0A%0AhttpInterceptor%3AInterceptor-%3EauthService%3AgetToken%3B%0AhttpInterceptor%3Ae401-%3EauthService%3AfetchToken%3B%0AhttpInterceptor%3Ae400-%3EauthService%3AredirectToLogin%3B%0A%0AloginGuard%3AcanActivate-%3EauthService%3AfetchUserInfo%3B%0A%0A%0A%7D

* layer diagram

https://dreampuf.github.io/GraphvizOnline/#digraph%20G%20%7B%0A%0Anode%5Bshape%3Dbox%5D%3B%0A%0A%0A%7Brank%3Dsame%3B%20getToken-%3EgetUserInfo-%3ErefreshToken-%3ErefreshUserInfo%20%5Bstyle%3Dinvis%5D%3B%20%7D%0A%0A%7Brank%3Dsame%3B%20fetchToken-%3EfetchUserInfo%20%5Bstyle%3Dinvis%5D%20%7D%0A%0AgetToken%20%5B%20label%3D%22%2B%20getToken%22%5D%3B%0AgetUserInfo%20%5B%20label%3D%22%2B%20getUserInfo%22%20%5D%3B%0ArefreshUser%20%5B%20label%3D%22-%20refreshUser%22%20%5D%3B%0ArefreshToken%20%5B%20label%3D%22-%20refreshToken%22%20%5D%3B%0ArefreshUserInfo%20%5B%20label%3D%22refreshUserInfo%22%20%5D%3B%0A%0ArefreshUser-%3E%7B%20refreshToken%3B%20refreshUserInfo%3B%20%7D%0A%0AfetchToken-%3E%7B%20getToken%3B%20refreshUser%3B%20%7D%0A%0AfetchUserInfo-%3E%7B%20getUserInfo%3B%20refreshUser%3B%20%7D%0A%0A%7D%0A