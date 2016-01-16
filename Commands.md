Defined in <a href="https://github.com/esrol/esrol/blob/master/apps/server/esrol-package.json#L24" target="_blank">Esrol</a>


## Run application in dev mode
```sh
$ npm run app
```
_This will start the application and you'll be able to see the output of <a href="http://eslint.org/" target="_blank">Eslint</a> in your console. At the same time <a href="http://nodemon.io/" target="_blank">Nodemon</a> will restart the app on file change and <a href="https://github.com/node-inspector/node-inspector" target="_blank">Node-Inspector</a> will be reachable in the browser at <a href="http://localhost:8080/debug?port=5858" target="_blank">http://localhost:8080/debug?port=5858</a>_

## Run application in production
```sh
$ npm run start
```

_This will start your application "forever" using <a href="https://github.com/Unitech/pm2" target="_blank">PM2</a>_

## Shut down from production
```sh
$ npm run stop
```

## Tests

```sh
$ npm run test
```

_Tests using <a href="https://mochajs.org/" _target="">Mocha</a>, but you can change that from `package.json`_

## Tests coverage

```sh
$ npm run coverage
```

_I'm using <a href="https://github.com/gotwarlost/istanbul" target="_blank">Istanbul</a> and for your convenience you have <a href="https://travis-ci.org/" target="_blank">Travis config</a> and <a href="https://coveralls.io/" target="_blank">Coveralss script</a>, so you can receive live notifications for build and coverage on every commit. You can change this from `package.json` as well._