The request object represents the HTTP request and it's using the Express.js request for a reference. Defined in <a href="https://github.com/esrol/esrol-router/blob/master/lib/router/request.js" target="_blank">Esrol-router - request.js</a>. Currently, only few methods are implemented.

* <a href="#path">path</a>
* <a href="#xhr">xhr</a>

## path
Contains the path part of the request URL.

```js
// example.com/users?sort=desc
req.path
// => "/users"
```

## xhr
A Boolean value that is true if the request’s “X-Requested-With” header field is “XMLHttpRequest”, indicating that the request was issued by a client library such as jQuery.

```js
req.xhr
// => true / false
```