The response object represents the HTTP response and it's using the Express.js response for a reference. Defined in <a href="https://github.com/esrol/esrol-router/blob/master/lib/router/response.js" target="_blank">Esrol-router - response.js</a>. Currently, only few methods are implemented.

* <a href="#status">status</a>
* <a href="#json">json</a>
* <a href="#redirect">redirect</a>

## Status

Set the HTTP status for the response. It is a chainable alias of response.statusCode.
```js
res.status(401).end();
```
## Json

Sends a JSON response.
```js
res.json({foo: 'bar'});
```

## Redirect

Redirects to the specified URL with 302 HTTP status code.
```js
res.redirect('http://example.com');
```
