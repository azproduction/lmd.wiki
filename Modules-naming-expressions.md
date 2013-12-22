Simple way to declare module in LMD build is simple `"name": "path"` expression in `"modules"` section. It is ok if your app consists of few modules, but if it grows it is not convenient to declare each module.

Assume that your app tree is:
```sh
app/
├── main.js
├── collections
│   ├── items.js
│   └── users.js
├── helpers
│   ├── date.js
│   └── string.js
├── models
│   ├── item.js
│   └── user.js
├── routers
│   └── main.js
├── templates
│   ├── app.html
│   ├── item.html
│   ├── items.html
│   ├── user.html
│   └── users.html
└── views
    ├── app.js
    ├── item.js
    └── user.js
```

To define all modules like `dirname/filename` you can just write single expression in `"modules"` section:

```js
{
    "modules": {
        "<%= dir[0] %>/<%= file %>": "*/*.{js,html}"
    }
}
```

LMD will find all modules matches [glob pattern](https://github.com/isaacs/node-glob#comparisons-to-other-fnmatchglob-implementations) `*/*.{js,html}` and declare each of them using [underscore-style naming template](http://lodash.com/docs#template) `"<%= dir[0] %>/<%= file %>"`.

### Template variables

Assume that full path of our module is `/Users/azproduction/glob/js/views/user.js`. LMD will extract some parts of this file and pass them into naming template: 

 * `*`
 * `dir`
 * `file`
 * `ext`
