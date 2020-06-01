##### Cross-Origin Resource Sharing (CORS)

CORS is a browser feature that is supported by all modern browser. For security reason, a javascript code on a web page tries to send request to origin (protocol + host name + port) that is different to the origin the web page comes from, browser receives the response but would not pass it to the running javascript code. This is called same-origin policy (SOP). CORS is a feature that is to remove this restriction to make cross-origin request possible. CORS needs to be set at the server that receives the cross-origin request, to indicate that it is willing to let the requester to use its resources.

CORS is often used in Angular front end with WebAPI backend, since these two sites belong to different origins but the fron end site needs to be able to request data from the backend.



