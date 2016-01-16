## This is
A wrapper of all Esrol server components for creating performance efficient, well structured - by following "convention over configuration" approach, but also configurable, server-side applications.

## TL;DR
The main goal is to provide a stable back-end solution, by not violating <a href="https://en.wikipedia.org/wiki/Separation_of_concerns" target="_blank">"separation of concerns principle"</a> in a way Node is best at. For example, this module doesn't have any template or view engine. <a href="https://www.nginx.com/" target="_blank">NGINX</a> is a perfect web server and the configuration takes just few minutes - use it for static content. We have awesome front-end frameworks with good template engines, we can use them and don't bother the server. If you have a performance issue on mobile like <a href="http://discuss.emberjs.com/t/why-is-ember-3x-5x-slower-on-android/6577" target="_blank">here</a> and <a href="https://meta.discourse.org/t/the-state-of-javascript-on-android-in-2015-is-poor/33889" target="_blank">here</a>, go to native apps - unfortunately at the moment Javascript can't solve every world problem. ES7 typed objects and other tweaks with JIT may make some difference, but we can't live in the past and hope for a better future.

_This is my personal opinion. You don't have to stick with it or feel offended_.

## Getting Started
* [Home :star:](https://github.com/esrol/esrol-server-app/wiki/Home)
* [Why :boom:](https://github.com/esrol/esrol-server-app/wiki/Why)
* [Hello World :cupid:](https://github.com/esrol/esrol-server-app/wiki/Hello-World)
* Guide
 * [Installation :runner:](https://github.com/esrol/esrol-server-app/wiki/Installation)
 * [Compatibility :warning:](https://github.com/esrol/esrol-server-app/wiki/Compatibility)
 * [Commands :zap:](https://github.com/esrol/esrol-server-app/wiki/Commands)
 * [Naming Conventions :name_badge:](https://github.com/esrol/esrol-server-app/wiki/Naming-Conventions)
 * [Startup Callback :telephone_receiver:](https://github.com/esrol/esrol-server-app/wiki/Startup-Callback)
 * [Initializers :electric_plug:](https://github.com/esrol/esrol-server-app/wiki/Initializers)
 * [Middlewares :bullettrain_side:](https://github.com/esrol/esrol-server-app/wiki/Middlewares)
 * [Routes :vertical_traffic_light:](https://github.com/esrol/esrol-server-app/wiki/Routes)
 * [Sockets :alien:](https://github.com/esrol/esrol-server-app/wiki/Sockets)
 * [Servers :sunglasses:](https://github.com/esrol/esrol-server-app/wiki/Servers)
 * [HTTP Request :waxing_crescent_moon:](https://github.com/esrol/esrol-server-app/wiki/Request) 
 * [HTTP Response :waning_crescent_moon:](https://github.com/esrol/esrol-server-app/wiki/Response) 
 * [Cluster :joy:](https://github.com/esrol/esrol-server-app/wiki/Cluster) 
* [How it Works :musical_note:](https://github.com/esrol/esrol-server-app/wiki/How-it-Works)
* [Benchmarks :ok_hand:](https://github.com/esrol/esrol-server-app/wiki/Benchmarks)
* [Contribution :clap:](https://github.com/esrol/esrol-server-app/wiki/Contribution)
* [Release Schedule :calendar:](https://github.com/esrol/esrol-server-app/wiki/Release-Schedule)
* [Tests :construction_worker:](https://github.com/esrol/esrol-server-app/wiki/Tests)
* [License :cop:](https://github.com/esrol/esrol-server-app/wiki/License)
* [FAQ :trollface:](https://github.com/esrol/esrol-server-app/wiki/FAQ)