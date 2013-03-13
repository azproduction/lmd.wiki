Start from LMD 1.10.6 you can write lmd config using JavaScript.

### `.lmd.js` module MUST exports `.lmd.json` format

Instead of doing this

```js
{
    "name": ".lmd.json example",

    "root": "../js",
    "output": "../index.lmd.js",
    "www_root": "../",
    "modules": {
        "main": "main.js",
        "dep": "dep.js"
    },
    "main": "main",
    "ie": false
}
```

You can write JavaScript file

```js
var projectRoot = "../js";

var inPackageModules = {
    main: "main.js",
    dep: "dep.js"
};

module.exports = {
    name: ".lmd.js example, you dynamically define config files",
    description: "Write JS instead of JSON!",

    root: projectRoot,
    output: "../index.lmd.js",
    www_root: "../",
    modules: inPackageModules,
    main: "main",
    ie: false
};
```

See [[LMD config]] for config format.
See [demo](http://lmdjs.org/examples/features/lmdjs_configs/), [code](https://github.com/azproduction/lmd/tree/master/examples/features/lmdjs_configs/)