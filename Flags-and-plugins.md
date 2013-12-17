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
`js` | false | Provides `require.js()`. Simple loaded for all javascripts. It works like `$.getScript()`. | [demo](http://lmdjs.org/examples/plugins/js/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/js/) | 
`css` | false | Provides `require.css()`. CSS loader. | [demo](http://lmdjs.org/examples/plugins/css/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/css/) | 
`image` | false | Provides `require.image()`. Image (pre)loader. | [demo](http://lmdjs.org/examples/plugins/image/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/image/) | 

### Tweaks of all Loaders (async, js, css, image, etc)

config | default | description | example | source
--- | --- | --- | --- | ---
`race` | false | set true if you are loads the same resources simultaneously |  | 
`parallel` | false |  enables simultaneous loading `require.js([a, b, c], ..)` resources will be **executed in load order**! And passed to callback in list order. | [demo](http://lmdjs.org/examples/plugins/parallel/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/parallel/)
`promise` | false | Enables promise interface for all loaders `require.js('a.js').then()`. Value should be a string with path to promise constructor e.g. `"$.Deferred"` | [demo](http://lmdjs.org/examples/plugins/promise/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/promise/)

### Environment-specific features

config | default | description | example | source
--- | --- | --- | --- | ---
`worker` | false | set true if LMD package will run as worker |  | 
`node` | false | set true if LMD package will run as Node.js script. | [demo](http://lmdjs.org/examples/plugins/node/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/node/) | 
`ie` | **true** | set false if script will run only in modern browsers |  | 
`opera_mobile` | false | set true if LMD package will run in Opera Mobile |  | 
`file_protocol` | false | set to true if LMD package itself or it parts will be loaded using `file://` protocol |  | 

### Extra module types

config | default | description | example | source
--- | --- | --- | --- | ---
`shortcuts` | false | It enables shortcuts/simlinks/synonyms for modules in LMD package. | [demo](http://lmdjs.org/examples/plugins/promise/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/promise/) | 
`amd` | false | It enables AMD RequreJS modules in LMD package. | [demo](http://lmdjs.org/examples/plugins/amd/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/amd/) | 

### Bulk require

config | default | description | example | source
--- | --- | --- | --- | ---
`match` | false | Provides `require.match(RegExp): Object` It requires every matched module | [demo](http://lmdjs.org/examples/plugins/match/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/match/) | 

### Stats and Code coverage

config | default | description | example | source
--- | --- | --- | --- | ---
`stats` | false | It enables `require.stats()` function - every module require, load, eval, call statistics.  | [demo](http://lmdjs.org/examples/plugins/stats/), [code](examples/plugins/stats/) |
`stats_coverage` | false | It enables code coverage for all in-package modules, you can use list of module names to cover only modules in that list. | [demo](http://lmdjs.org/examples/plugins/stats_coverage/), [code](https://github.com/azproduction/lmd/tree/master/examples/plugins/stats_coverage/) | 
`stats_coverage_async` | false | enables code coverage for all off-package function-modules for that option you can NOT use list of off-package module names. This options is VERY HEAVY +50Kb sources. Each async LMD module will be parsed and patched on the client - it may take A LOT of time | | 
`stats_sendto` | false | It provides `require.stats.sendTo(host[, reportName])` function. It POSTs stats&coverage report to specified stats server. Should be true or url string. | | 

### Source optimisations 

config | default | description | example | source
--- | --- | --- | --- | ---
`optimize` | false | It will generate optimized version of all own plugins, but not your modules. | | 
`pack` | false | It will minify all scripts using UglifyJS 1.x. It enables `optimize`. | | 
`pack_options` | {} | Options of `pack`. Should be an object. [More info](https://github.com/mishoo/UglifyJS/blob/master/uglify-js.js#L8-L10) | | 
`lazy` | false | Enables lazy interpretation of all modules. Modules will be turned into string and evaled on demand. |  | 

### Config inheritance dependencies and mixins

config | default | description | example | source
--- | --- | --- | --- | ---
`mixins` | [] | List of lmd configs to be mixed with current. You can mix your build configs (eg `lmd build index+ru+dev`) to create your special builds. | [demo](http://lmdjs.org/examples/features/mixins/), [code](examples/features/mixins/) | 
`depends` | false | Property that enables dependencies lookup for each module. You can notify LMD by adding global "depends" parameter or specify "depends" for each module. Can be true or mask string e.g. "*.lmd.json" | [demo](http://lmdjs.org/examples/features/depends/), [code](examples/features/depends/) | 
`extends` | false | Configs can inherit from another configs (eg development extends production). Should be a path string to another lmd config e.g `"prod.lmd.json"` | [demo](http://lmdjs.org/examples/features/extends/), [code](examples/features/extends/) | 