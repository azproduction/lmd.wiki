 * [[Getting started]]

## See examples

 * [Demos](https://github.com/azproduction/lmd/tree/master/examples/demos) - few demo applications made with LMD. For example, using [Backbone.js](https://github.com/azproduction/lmd/tree/master/examples/demos/backbone_lmd)
 * [Plugins](https://github.com/azproduction/lmd/tree/master/examples/plugins) - examples for all LMD plugins. See to know how to use them. See also [[Flags and Plugins]].
 * [Features](https://github.com/azproduction/lmd/tree/master/examples/features) - examples for special LMD features such as [interpolation](https://github.com/azproduction/lmd/tree/master/examples/features/interpolation), [glob](https://github.com/azproduction/lmd/tree/master/examples/features/glob) and more

## Configure

 * [[LMD config]] - all-in-one example
   * [[LMD JavaScript config]] - if you want to write special config or just hate static configs(JSON) - use `.lmd.js` format!
 * [[Flags and Plugins]] - list of lmd plugins and tune flags
 * [[Modules Naming Expressions]] - how to define similar modules in one line of code
 * [[Supported modules]] - what kind of modules can LMD use
 * [[AMD modules]] - how to use AMD/RequireJS modules in LMD (how to migrate)
 * [[Adopting modules]] - how to add 3-party module, like jQuery or Backbone
 * [[Module sandbox]] - how to prevent module from using require
 * [[Module dependencies]] - how to configure if module has strong dependencies
 * [[Styles builder]] - how to assemble css using lmd
 * [[Bundles]] - how to separate application into big parts and load bunch of modules on demand
 * [[LMD dir structure]] - what is in the `.lmd` dir

## Add features

 * [[Off-package modules]] - how to use modules located on the server
 * [[LocalStorage cache]] - how to add bullet-proof cache
 * [[Loading custom JS CSS files]] - how to load custom JavaScript or CSS file
 * [[Shortcuts]] - how to use short names/synonyms for modules
 * [[Workers and Node]] - how to run LMD build as Worker or Node.js script

## Build
 
 * [[CLI]] - LMD command line interface
 * [[LMD API]] - Building from Node.js
 * [[Watcher]] - Auto rebuilding
 * [Grunt.js LMD plugin](https://github.com/azproduction/grunt-lmd)

## Maintain

 * [[SourceMap]]
 * [[Analytics and Code coverage]]

## Create own LMD plugin

 * [[User-made plugins]] - how to add custom feature to LMD, like font loader
 * [[LMD Plugins overview]] - basis of LMD plugins: plugin format, sandbox structure and preprocessors
 * [[List of internal LMD events]] - list of events that LMD plugins uses to communicate

## LMD and IDEs

 * [LMD Autocomplete - lmd.scope.js file](https://gist.github.com/azproduction/5625720)
 * [Configuring JavaScript Libraries in WebStorm](http://www.jetbrains.com/webstorm/webhelp/configuring-javascript-libraries.html)

## Further reading
 * [[LMD require]] - algorithm of LMD `require()`