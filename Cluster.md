Defined in <a href="https://github.com/esrol/esrol-servers/blob/master/lib/cluster/cluster.js" target="_blank">Esrol-servers</a> and implemented in <a href="https://github.com/esrol/esrol-server-app/blob/master/lib/components/servers/servers.js#L97" target="_blank">Esrol-server-app</a>

<a href="https://nodejs.org/api/cluster.html" target="_blank">Node Cluster API</a> is implemented as a component, so everything that you need to do is to enable it from `config.json` file. 

_app/config/config.json_
```json
"cluster": {
  "enabled": true,
  "cores": "auto"
},
"servers": {
  "http": {
    "enabled": false,
    "port": 3333,
    "methods": ["get", "put", "post", "delete"],
    "webSockets": false,
    "cluster": false
  },
  "https": {
    "enabled": false
  },
  "tcp": {
    "enabled": true,
    "port": 3334,
    "allowHalfOpen": false,
    "pauseOnConnect": false
  },
  "udp": {
    "type": "udp4",
    "enabled": false,
    "port": 3335
  }
}
```
_If `cores` property has an `auto` value, `require('os').cpus().length` will be used. If you want, you can specify the number by putting an int value - 4 - for four cores. If you need more information about `cluster`, please refer to <a href="https://nodejs.org/api/cluster.html" target="_blank">Node Cluster API</a>_

## Note
If you have enabled HTTP server and want to run in cluster, make sure that you have enabled cluster it in both places:  
_app/config/config.json_
```json
"cluster": {
  "enabled": true,
  "cores": "auto"
},
"servers": {
  "http": {
    "enabled": true,
    "port": 3333,
    "methods": ["get", "put", "post", "delete"],
    "webSockets": false,
    "cluster": true
  },
  "https": {
    "enabled": false
  },
  "tcp": {
    "enabled": false,
    "port": 3334,
    "allowHalfOpen": false,
    "pauseOnConnect": false
  },
  "udp": {
    "type": "udp4",
    "enabled": false,
    "port": 3335
  }
}
```

