Defined in <a href="https://github.com/esrol/esrol-servers/tree/master/lib" target="_blank">Esrol-servers</a> and implemented in <a href="https://github.com/esrol/esrol-server-app/blob/master/lib/components/servers/servers.js" target="_blank">Esrol-server-app</a>

The sockets component allows you to handle sockets from different types of servers. Each handle must export `onRequest` method.

* <a href="#tcp">TCP</a>  
* <a href="#udp">UDP</a>  
* <a href="#http-websocket">HTTP WEBSOCKET</a>  

## TCP
_app/sockets/tcp/index.js_
```js
'use strict';
module.exports = class Index {

  static onRequest(socket) {
    // code
  }

};

```
## UDP

_app/sockets/udp/index.js_
```js
'use strict';
module.exports = class Index {

  static onRequest(message, info) {
    // code
  }
  
};
```

## HTTP WEBSOCKET

_app/sockets/http-websocket/index.js_
```js
'use strict';
module.exports = class Index {

  static onRequest(socket) {
    // code
  }

};

```