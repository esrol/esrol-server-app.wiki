This page is a time table for future releases. It is used to track dates and volunteers for each release.

Esrol is using <a href="http://semver.org/" target="_blank">SemVer</a> strategy.
_<a href="https://github.com/esrol/esrol" target="_blank">Esrol</a> will follow esrol-server-app release cycle._

## Table
| Date | Version | Features | Issues | Responsible |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 2016-02-15 | 0.23.0 | Middlewares - sockets middlewares || Ivaylo Ivanov|
| 2016-02-05 | 0.22.0 | Routes - before route hook || Ivaylo Ivanov|
| 2016-01-05 / 2016-01-25 | 0.21.0 | Routes - namespaces || Ivaylo Ivanov|
| 2016-01-05 / 2016-01-15 | 0.2.0 ||| Ivaylo Ivanov |  |


## Notes
 * 0.23.0 - New features:
  * Middlewares - _sockets middlewares_ - We can't use the same code from HTTP middlewares, since HTTP middlewares accept 3 params `req`, `res` and `next`. Sockets on the other hand will have `socket`, `next` for `TCP` and `HTTP WEBSOCKET`, and `message`, `info`, `next` for `UDP` 
 * 0.22.0 - New features:
  * Routes - _before route hook_ - The route hook will be called right after the middlewares are resolved. For example if you define `beforeGetMultipleRecords`, `getMultipleRecords` will be called after `beforeGetMultipleRecords`. This way, authentication and authorization can be moved to `beforeGetMultipleRecords` and achieve better separation of concerns
 * 0.21.0 - New features:
  * Routes - _namespaces_ - Namespaces will allow to set a version of your api, which is usefull when implementing homogeneous versioning in <a href="https://en.wikipedia.org/wiki/Service-oriented_architecture" target="_blank">SOA</a>
 * 0.2.0 - Initial stable release