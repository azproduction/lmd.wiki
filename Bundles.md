 - Property/Flag: `bundles`

Sometimes you need to separate your application into few big parts to optimize application startup performance. 

For example your application has the main screen and the options screen. And you know that most of visitors see only main screen and only few visitors open the options screen. Thats is why you want to split your applications into main part and options screen. 

Assume that your options screen consists of `optionsTemplate`, `optionsView`, `addressFormatter` and so on. It also depends on some modules, which located in the "main part" of your build. In this case worse way to lazy load these modules is to use `require.async()`. Because +3 http requests are bad.

But you can join modules of options screen into one bundle and load bunch of modules with only http request.

**Bundle** in case of LMD is bunch of modules. There are 2 kinds of bundles: "executable bundle" (like .exe) - the common result of lmd build and "library of modules" (like .dll).

**Example**

1) Version without bundles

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
var OptionsView = require('optionsView');
var optionsView = null;

function showOptions() {
    if (!optionsView) {
        optionsView = new OptionsView();
        optionsView.$el.appendTo('body');
    }

    optionsView.show();
}

// This is rare user action
$('button').click(showOptions);
```

2) Version with bundles

index.lmd.json
```js
{
    "root": "../js",
    "output": "../index.js",

    "modules": {
        "index": "index.js",

        "bundle-options": "@index-bundle-options.js"
    },

    "bundles": {
        "options": {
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

index.js
```js
var optionsView = null;

function showOptions() {
    if (optionsView) {
        return optionsView.show();
    }
    require.bundle('bundle-options')
    .pipe(function () {
        if (!optionsView) {
            optionsView = new OptionsView();
            optionsView.$el.appendTo('body');
        }

        return optionsView.show();
    });
}

// This is rare user action
$('button').click(showOptions);
```