* <a href="#File-System">File System</a>
* <a href="#Javascript">Javascript</a>

## File System
When your application starts, Esrol will look for config.json in `app/config/config.json`, then in `app/initializers` and `app/middlewares`, and depending on your configuration - `app/routes` and `app/sockets` for `.js` files.
Esrol is using dashes for files, like:

`initializers\redis.js`  
`initializers\body-parser.js`  
`initializers\on-startup.js`  
`middlewares\jwt-token.js`  
`middlewares\authenticate.js`  

## Javascript
Esrol is using camelCase for variables and PascalCase for classes:

```js
let foo = {};
```

```js
let longName = {};
```

```js
class Foo {};
```

```js
class FooBar {};
```