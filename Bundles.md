 - Property/Flag: `bundles`, `bundles_callback`

Sometimes you need to separate your application into few big parts to optimize application startup performance. 

For example your application has the main screen and the options screen. And you know that most of visitors see only main screen and only few visitors open the options screen. Thats is why you want to split your applications into main part and options screen. 

Assume that your options screen consists of `optionsTemplate`, `optionsView`, `addressFormatter` and so on. It also depends on some modules, which located in the "main part" of your build. In this case worse way to lazy load these modules is to use `require.async()`. Because +3 http requests are bad.

But you can join modules of options screen into one bundle and load bunch of modules with only http request.

**Bundle** in case of LMD is bunch of modules. There are 2 kinds of bundles: "executable bundle" (like .exe) - the common result of lmd build and "library of modules" (like .dll).

**Example**

This is version without bundles

index.lmd.json
```js
{
    "root": "../js",
    "output": "../index.js",

    "modules": {
        "index": "index.js",
        "optionsTemplate": "templates/options.html",
        "optionsView": "views/options.js",
        "addressFormatter": "formatters/address.js"
    },

    "main": "index",
    "promise": "$.Deferred",
    "ie": false
}
```

index.js
```js
var optionsView = null;

function showOptions() {
    if (!optionsView) {
        optionsView = new (require('optionsView'))();
        optionsView.$el.appendTo('body');
    }

    optionsView.show();
}

// This is rare user action
$('button').click(showOptions);
```

Now you can move `optionsTemplate`, `optionsView` and `addressFormatter` into bundle by declaring "bundles" section in your config file. Bundle format is the same as LMD json config. You may define plugins, output file, use extends, mixins and so on. Now you need to declare this bundle in your modules section as shortcut or use direct url to your bundle. This is required because for LMD executable bundle is external resource (.dll) which can be moved to any location: another dir during project build, CDN or statics server.

index.lmd.json
```js
{
    "root": "../js",
    "output": "../index.js",

    "modules": {
        "index": "index.js",
        
        // declare bundles as shortcut to relative resource
        // you ay also use absolute paths like "@http://cdn/bundles/index-bundle-options.js"
        "bundle-options": "@index-bundle-options.js"
    },

    // declare bundles section
    // name of bundle is optional
    // bundles section can be also an array on anonymous bundles
    "bundles": {
        "options": {
            // define a bunch of modules
            // you may also define "main" module and bundle loader will execute "main" module on load
            "modules": {
                "optionsTemplate": "templates/options.html",
                "optionsView": "views/options.js",
                "addressFormatter": "formatters/address.js"
            }
        }
    },

    "main": "index",
    "promise": "$.Deferred",
    "shortcuts": true,
    "ie": false
}
```

Now we need to update our `index.js` file and create `loadAndShowOptions()` function:

index.js
```js
var optionsView = null;

function showOptions() {
    if (!optionsView) {
        optionsView = new (require('optionsView'))();
        optionsView.$el.appendTo('body');
    }

    optionsView.show();
}

function loadAndShowOptions() {
    // you can also load bundle, using direct bundle url
    // in our case this is 'index-bundle-options.js'
    require.bundle('bundle-options').pipe(showOptions);
}

// This is rare user action
$('button').click(loadAndShowOptions);
```

See [examples/features/bundles](https://github.com/azproduction/lmd/tree/master/examples/features/bundles) for example. [Live example](http://azproduction.github.io/lmd/examples/features/bundles/)

**Note:**

 - Bundle is external resource related to lmd executable. You need to use direct url to bundle or declare bundle as shortcut.
 - Bundles can not be cached in localStorage, using `cache` plugin.
 - Bundle (.dll) is simple jsonp file. [Example](https://github.com/azproduction/lmd/blob/master/examples/features/bundles/index-bundle-textarea.js#L2)
 - Bundle "jsonp callback" is variable from build to build by default. But you can freeze it by defining `bundles_callback` property (eg `"bundles_callback": "_addBundle"`)