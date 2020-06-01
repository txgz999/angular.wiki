##### Cross-Origin Resource Sharing (CORS)

CORS is a browser feature that is supported by all modern browser. For security reason, a javascript code on a web page tries to send request to origin (protocol + host name + port) that is different to the origin the web page comes from, browser receives the response but would not pass it to the running javascript code. This is called same-origin policy (SOP). CORS is a feature that is to remove this restriction to make cross-origin request possible. CORS needs to be set at the server that receives the cross-origin request, to indicate that it is willing to let the requester to use its resources.

CORS is often used in Angular front end with WebAPI backend, since these two sites belong to different origins but the front end site needs to be able to request data from the backend. In the following, I will focus on this environment.

##### Headers
Not every http header in the response would be available to client-side code. One example is the content disposition. In order for Angular code to get this header, we need to add a setting at WebAPI side, for example in web.config:
```xml
<httpProtocol>
  <customHeaders>
    ...
    <add name="Access-Control-Expose-Headers" value="Content-Disposition" />
  </customHeaders>
</httpProtocol>
```
```javascript
this.http.get(url, { observe: 'response' }).subscribe(response => {
  const disposition = response.headers.get('content-disposition');
});
```
For details, see https://stackoverflow.com/questions/45480738/with-angulars-new-httpclient-how-can-i-get-all-headers-when-subscribing-to-the/45482346#45482346.




