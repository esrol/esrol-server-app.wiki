Defined in <a href="https://github.com/esrol/esrol-router/tree/master/lib" target="_blank">Esrol-router</a> and implemented in <a href="https://github.com/esrol/esrol-server-app/blob/master/lib/components/servers/servers.js#L220" target="_blank">Esrol-server-app</a>

* <a href="#about">About</a>
* <a href="#router">Router</a>
* <a href="#multiple-records">Multiple Records</a>
* <a href="#single-record">Single Record</a>
* <a href="#404">404</a>

## About
The Routes are application end points (URIs). Depending on the request protocol, they are two different types - HTTP and HTTPS. Currently, only HTTP is implemented. 

Each route can have multiple methods to handle different request types (GET, PUT, POST, DELETE..) for the same end point. Methods can handle requests for single or multiple records and the method's name should start with the request type.

## Router

Esrol is using <a href="https://en.wikipedia.org/wiki/Representational_state_transfer" target="_blank">RESTful</a> architecture for implementing web service APIs. The implementation for routing is trough <a href="https://github.com/esrol/esrol-router/blob/master/lib/router/router.js#L74" target="_blank">simple string manipulation</a>.

Examples for matching end points:  
_app/routes/http-routes/posts.js_
```js
'use strict';

module.exports = class Posts {

  static get url() {
    return '/posts';
  }

  static getMultipleRecords(req, res) {

  }

  static getSingleRecord(req, res) {

  }

};

```
`www.example.com/posts` will match `/posts` as `url` property and {type}MulitpleRecords as method  
`www.example.com/posts/` will match `/posts` as `url` property and {type}MulitpleRecords as method  
`www.example.com/posts//` will be 404  
`www.example.com/posts/1` will match `/posts` as `url` property and {type}SingleRecord as method  
`www.example.com/posts/1/` will match `/posts` as `url` property and {type}SingleRecord as method   
`www.example.com/posts/1//` will be 404 
`www.example.com/posts/1/foo` will be 404   
`www.example.com/posts/foo/bar` will be 404  

_type_ is the request method type (eg: GET, POST, DELETE etc)

## Multiple Records

To take all posts, the route must look like this:

_app/routes/http-routes/posts.js_
```js
'use strict';

module.exports = class Posts {

  static get url() {
    return '/posts';
  }

  static getMultipleRecords(req, res) {
    // code ..
  }

};

```

Pay attention on the `url` property. Each route must exports `url` property with end point as a string.

## Single record

To get the first post only `/posts/1`, the route must look like this:

_app/routes/http-routes/posts.js_
```js
'use strict';

module.exports = class Posts {

  static get url() {
    return '/posts';
  }

  static getMultipleRecords(req, res) {
    // code for multiple records..
  }

  static getSingleRecord(req, res) {
    req.record // if the request is posts/1 req.record will evaluate 1
  }

};

```

As you can see from the example above, you can access the member value from `req.record`.

Respectively, to consume HTTP DELETE request and delete user with id 18, you must add `deleteSingleRecord` method

_app/routes/http-routes/users.js_
```js
'use strict';

module.exports = class Users {

  static get url() {
    return '/users';
  }

  static getMultipleRecords(req, res) {
    // code for multiple records..
  }

  static getSingleRecord(req, res) {
    req.record // if the request is users/12 req.record will evaluate 12
  }

  static deleteSingleRecord(req, res) {
    req.record // if the request is users/18 req.record will evaluate 18
  }

};

```

## 404

If there is no route to handle the request, the server will respond with status 404. However, if you want to handle all 404 requests, all you need to do is to create four-oh-four route:

_app/routes/http-routes/four-oh-four.js_
```js
'use strict';

module.exports = class FourOhFour {

  static get url() {
    return '/fourOhFour';
  }

  static all(req, res) {
    // code ..
  }

};

```

***

More features to come in the <a href="https://github.com/esrol/esrol-server-app/wiki/Release-Schedule" target="_blank">following releases</a>