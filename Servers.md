Defined in <a href="https://github.com/esrol/esrol-servers/tree/master/lib" target="_blank">Esrol-servers</a> and implemented in <a href="https://github.com/esrol/esrol-server-app/blob/master/lib/components/servers/servers.js" target="_blank">Esrol-server-app</a>

At the moment, Esrol allows you to create 4 different server types in your application: HTTP, TCP, UDP and HTTP WEBSOCKET. The process of enabling a server is pretty easy:

* <a href="#http">HTTP</a>
* <a href="#tcp">TCP</a>
* <a href="#udp">UDP</a>
* <a href="#http-websocket">HTTP WEBSOCKET</a>
* <a href="#all">ALL</a>

## HTTP
_app/config/config.json_
```js
{
  "cluster": {
    "enabled": false,
    "cores": "auto"
  },
  "servers": {
    "http": {
      "enabled": true,
      "port": 3333,
      "methods": ["get", "put", "post", "delete", "options"],
      "webSockets": false,
      "cluster": false
    },
    "tcp": {
      "enabled": false,
      "port": 3334,
      "allowHalfOpen": false,
      "pauseOnConnect": false
    },
    "udp": {
      "enabled": false,
      "type": "udp4",
      "port": 3335
    }
  }
}
```
## TCP
_app/config/config.json_
```js
{
  "cluster": {
    "enabled": false,
    "cores": "auto"
  },
  "servers": {
    "http": {
      "enabled": false,
      "port": 3333,
      "methods": ["get", "put", "post", "delete", "options"],
      "webSockets": false,
      "cluster": false
    },
    "tcp": {
      "enabled": true,
      "port": 3334,
      "allowHalfOpen": false,
      "pauseOnConnect": false
    },
    "udp": {
      "enabled": false,
      "type": "udp4",
      "port": 3335
    }
  }
}
```

## UDP
_app/config/config.json_
```js
{
  "cluster": {
    "enabled": false,
    "cores": "auto"
  },
  "servers": {
    "http": {
      "enabled": false,
      "port": 3333,
      "methods": ["get", "put", "post", "delete", "options"],
      "webSockets": false,
      "cluster": false
    },
    "tcp": {
      "enabled": false,
      "port": 3334,
      "allowHalfOpen": false,
      "pauseOnConnect": false
    },
    "udp": {
      "enabled": true,
      "type": "udp4",
      "port": 3335
    }
  }
}
```

## HTTP WEBSOCKET
_app/config/config.json_
```js
{
  "cluster": {
    "enabled": false,
    "cores": "auto"
  },
  "servers": {
    "http": {
      "enabled": true,
      "port": 3333,
      "methods": ["get", "put", "post", "delete", "options"],
      "webSockets": true,
      "cluster": false
    },
    "tcp": {
      "enabled": false,
      "port": 3334,
      "allowHalfOpen": false,
      "pauseOnConnect": false
    },
    "udp": {
      "enabled": false,
      "type": "udp4",
      "port": 3335
    }
  }
}
```
_Note: you need to enable both HTTP server and HTTP webSockets in order to use HTTP WEBSOCKETS_

## ALL
If you need for some unknown reason to create all servers in one instance, just enable them:

_app/config/config.json_
```js
{
  "cluster": {
    "enabled": false,
    "cores": "auto"
  },
  "servers": {
    "http": {
      "enabled": true,
      "port": 3333,
      "methods": ["get", "put", "post", "delete", "options"],
      "webSockets": true,
      "cluster": false
    },
    "tcp": {
      "enabled": true,
      "port": 3334,
      "allowHalfOpen": false,
      "pauseOnConnect": false
    },
    "udp": {
      "enabled": true,
      "type": "udp4",
      "port": 3335
    }
  }
}
```