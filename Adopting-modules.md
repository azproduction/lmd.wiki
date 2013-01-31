 - Module parameters: exports, require

If you are using jquery as in-package module or any other module without exports. LMD can easily convert it to LMD format.
You may add `"exports"` and/or `"require"` to your module descriptor to notify LMD that this module should be converted to LMD format.
The design of non-lmd2lmd patching is close to require.js shim

**Example**

You have one 3-party module and you have to include it to the LMD-package.
```javascript
function pewpew () {

}

function ololo() {

}

var someVariable = "string";
```

It easy, just add `"exports"` to your module descriptor, add "require" to start module deps:
```javascript
"third_party_module_b": {
    "path": "vendors/other_module.js",
    "exports": {
        "pewpew": "pewpew",
        "ololo": "ololo",
        "someVariable": "someVariable"
    } // return ALL THE SUFF!!!
}
```

Or return just one exports, and some deps
```javascript
"third_party_module_b": {
    "path": "vendors/other_module.js",
    "exports": "pewpew || ololo", // or var name "pewpew"

    // Modules may have some deps
    "require": {
        "third_party_module_b": "third_party_module_b-dep",
        "someGlobal": "Function"
    }
}
```

LMD will make a LMD module from you code (while building LMD-package)

```javascript
(function (require) { // << added
var third_party_module_b = require("third_party_module_b-dep"), // << added
    someGlobal = require("Function"); // << added

function pewpew () {

}

function ololo() {

}

var someVariable = "string";

return pewpew || ololo; // << added
}) // << added
```

`"exports"` should be valid JavaScript code or object of valid JavaScript

You may use more complex exports as `"exports": "require('$').noConflict(true)"` if you are exporting jQuery.

**Note** Try not to use complex expressions!

See [demo](http://azproduction.ru/lmd/examples/demos/backbone_lmd/), [code](https://github.com/azproduction/lmd/tree/master/examples/demos/backbone_lmd)