Esrol will call the callback _(if passed)_, when all components are included, initializers are resolved, and enabled servers are listening. You can execute custom code from there, if you need, but this is not desirable.
```js
'use strict';
let App = require('esrol-server-app');
let path = require('path');
new App(path.join(__dirname, 'app'), () => {
  console.log ('Server(s) are listening and startup is finished.');
});

```