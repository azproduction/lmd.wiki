## Plugins

### CommonJS/Modules Loaders

config | default | description | example | source
--- | --- | --- | --- | ---
`async` | false | Provides `require.async()` function. if modules uses external modules set this to true. | [demo](http://lmdjs.org/examples/plugins/async/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/async/) |
`async_plain` | false | This is option of `async`. It enables async require of both CommonJS modules and function-modules | | 
`async_plainonly` | false | This is option of `async`. If you are using only plain CommonJS modules enable that flag instead of `async_plain`.  | [demo](http://lmdjs.org/examples/plugins/async_plainonly/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/async_plainonly/)  | 
`preload` | false | Provides `require.preload()` function. This plugins is similar to `async`, it only caches modules without executing them. | [demo](http://lmdjs.org/examples/plugins/preload/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/preload/) | 
`preload_plain` | false | same as `async_plain` | | 
`preload_plainonly` | false | same as `async_plainonly` | | 

### LocalStorage Cache

config | default | description | example | source
--- | --- | --- | --- | ---
`cache` | false | It stores all application lmd itself + all modules in localStorage this flag will force all modules to be lazy. | [demo](http://lmdjs.org/examples/plugins/cache/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/cache/) | 
`cache_async` | false | It enables localStorage cache for `require.async()` | [demo](http://lmdjs.org/examples/plugins/cache_async/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/cache_async/) | 

### Resource Loaders

config | default | description | example | source
--- | --- | --- | --- | ---
`js` | false | Provides `require.js()`. Simple loaded for all javascripts. It works like `$.getScript()`. | [demo](http://lmdjs.org/examples/plugins/js/), [code](examples/plugins/js/) | 
`css` | false | Provides `require.css()`. CSS loader. | [demo](http://lmdjs.org/examples/plugins/css/), [code](examples/plugins/css/) | 
`image` | false | Provides `require.image()`. Image (pre)loader. | [demo](http://lmdjs.org/examples/plugins/image/), [code](examples/plugins/image/) | 

### Tweaks for all loaders (async, js, css, image, etc)

  * `race` - set true if you are performing simultaneous loading of the same resources
  * `parallel` - enables simultaneous loading `require.js([a, b, c], ..)` resources will be executed in load order! And passed to callback in list order. See [demo](http://lmdjs.org/examples/plugins/parallel/), [code](examples/plugins/parallel/)
  * `promise` - enables promise interface for all loaders `require.js('a.js').then()`. See [demo](http://lmdjs.org/examples/plugins/promise/), [code](examples/plugins/promise/)

### Environment optimization

  * `worker` - set true if LMD package will run as worker
  * `node` - set true if LMD package will run as Node.js script. See [demo](http://lmdjs.org/examples/plugins/node/), [code](examples/plugins/node/)
  * `ie` - **enabled by default** set false if script will run only in modern browsers
  * `opera_mobile` - set true if LMD package will run in Opera Mobile
  * `file_protocol` - set to true if LMD package itself or it parts will be loaded using `file://` protocol

### Extra module types

  * `shortcuts` - enables shortcuts in LMD package. See [demo](http://lmdjs.org/examples/plugins/promise/), [code](examples/plugins/promise/) (promise example uses shortcuts)
  * `amd` - enables AMD RequreJS modules in LMD package. See [demo](http://lmdjs.org/examples/plugins/amd/), [code](examples/plugins/amd/)

## Module management

  * `match` - enables `require.match(RegExp): Object` requires every matched module name. See [demo](http://lmdjs.org/examples/plugins/match/), [code](examples/plugins/match/)

### Stats and Code coverage

  * `stats` - enables `require.stats()` function - every module require, load, eval, call statistics. See [demo](http://lmdjs.org/examples/plugins/stats/), [code](examples/plugins/stats/)
  * `stats_coverage` - enables code coverage for all in-package modules, you can use list of module names to cover only modules in that list. See [demo](http://lmdjs.org/examples/plugins/stats_coverage/), [code](examples/plugins/stats_coverage/)
  * `stats_coverage_async` - enables code coverage for all off-package function-modules for that option you can NOT use list of off-package module names. This options is VERY HEAVY +50Kb sources. Each async LMD module will be parsed and patched on the client - it may take A LOT of time
  * `stats_sendto` - enables `require.stats.sendTo(host[, reportName])` function. It POSTs stats&coverage report to specified stats server