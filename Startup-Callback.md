Defined in <a href="https://github.com/esrol/esrol/blob/master/apps/server/app.js" target="_blank">Esrol</a>

Esrol will call the callback _(if passed)_, when all components are included, initializers are resolved, and enabled servers are listening. You can execute custom code from there, if you need, but this is not desirable.

_app.js_
```js
'use strict';
let App = require('esrol-server-app');
let path = require('path');
new App(path.join(__dirname, 'app'), () => {
  console.log ('Server(s) are listening and startup is finished.');
});

```