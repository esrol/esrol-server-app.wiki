## This is
A wrapper of all Esrol server components for creating performance efficient, well structured - by following "convention over configuration" approach, but also configurable, server-side applications.

## TL;DR
The main goal is to provide stable back-end solution, by not violating <a href="https://en.wikipedia.org/wiki/Separation_of_concerns" target="_blank">separation of concerns principle</a> and do what Node is best at. For example, this module doesn't have any template or view engine. <a href="https://www.nginx.com/" target="_blank">NGINX</a> is a perfect web server and the configuration takes just few minutes - use it for static content. We have awesome front-end frameworks with good template engines, use them, don't bother the server. If you have a performance issue on mobile like <a href="http://discuss.emberjs.com/t/why-is-ember-3x-5x-slower-on-android/6577" target="_blank">here</a> and <a href="https://meta.discourse.org/t/the-state-of-javascript-on-android-in-2015-is-poor/33889" target="_blank">here</a>, go to native apps - unfortunately at the moment Javascript can't solve every world problem. ES7 typed objects and other tweaks with JIT may make some difference, but we can't live in the past or hope for a better future.

_This is my personal opinion. You don't have to stick with it or feel offended_.

## Getting Started
* [Why](https://github.com/esrol/esrol-server-app/wiki/Why)
* [Hello World](https://github.com/esrol/esrol-server-app/wiki/Hello-World)
* Guide
 * [Installation](https://github.com/esrol/esrol-server-app/wiki/Installation)
 * [Compatibility](https://github.com/esrol/esrol-server-app/wiki/Compatibility)
 * [Commands](https://github.com/esrol/esrol-server-app/wiki/Commands)
 * [Initializers](https://github.com/esrol/esrol-server-app/wiki/Initializers)
 * [Middlewares](https://github.com/esrol/esrol-server-app/wiki/Middlewares)
 * [Routes](https://github.com/esrol/esrol-server-app/wiki/Routes)
 * [Sockets](https://github.com/esrol/esrol-server-app/wiki/Sockets)
 * [Cluster](https://github.com/esrol/esrol-server-app/wiki/Cluster)
* [How it Works](https://github.com/esrol/esrol-server-app/wiki/How-it-Works)
* [Examples](https://github.com/esrol/esrol-server-app/wiki/Examples)
* [Benchmarks :ok_hand:](https://github.com/esrol/esrol-server-app/wiki/Benchmarks)
* [Contribution](https://github.com/esrol/esrol-server-app/wiki/Contribution)
* [Tests](https://github.com/esrol/esrol-server-app/wiki/Tests)
* [License](https://github.com/esrol/esrol-server-app/wiki/License)
* [FAQ](https://github.com/esrol/esrol-server-app/wiki/FAQ)
