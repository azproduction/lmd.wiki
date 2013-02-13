## Simple explanation

This 3 lines explains how the require works in most cases.

```js
function require(name) {
    return cache[name] || modules[name] || window[name];
}
```

## Complex explanation

 * If module under `name` is in cache - **return** `cache[name]`
 * lookup `modules` object 
 * If there is a module under `name` and this module is `@shortcut` then `name` become string "shortcut"
   * `module` become `modules[shortcut]`
 * if `module` !undefined
   * `module` is lazy - a string && `.startsWith('(function(')`
     * `module` become `Function('return ' + module)()`
   * `module` is callable -> call that module, passing `require`, `exports` and `module` (`module.exports` === `exports`)
     * cache `module.exports` under key `name`
     * **return** `module.exports`
   * `module` is not callable
     * cache `module` under key `name`
     * **return** `module`
 * if `module` undefined then **return** `globals[name]` without cache
