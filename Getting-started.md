You can also watch "consolecast" of this example powered by ascii.io http://ascii.io/a/3616

Lets create a simple project with LMD.

## Imagine that your dir structure is

```bash
getting_started/
├── i18n/
│   ├── en.json
│   └── ru.json
├── index.html
├── index.lmd.js
├── js/
│   └── main.js
└── tpls/
    └── name.html
```

## 0. Install LMD

```bash
$ npm install lmd -g
```

## 1. List all files

```bash
$ cat index.html
<!DOCTYPE html>
<html>
    <head>
        <title>Getting started with LMD</title>
    </head>
    <body>
        <div id="name"></div>
        <script src="index.lmd.js"></script>
    </body>
</html>

$ cat js/main.js
var i18n = require('i18n'),
    name = require('name');

document.getElementById('name').innerHTML = name.replace('#{name}', i18n.name.replace('#', prompt('Your name', '')));

$ cat i18n/en.json
{
    "name": "My name is #"
}
```

## 2. Setup lmd

```bash
$ lmd init
info:
info:    .lmd initialised
info:
$ ls -a
.lmd       i18n       index.html js         tpls
```

`lmd init` == `mkdir .lmd`

## 3. Create build config

```bash
$ lmd create index
info:
info:    Build `index` (.lmd/index.lmd.json) created
info:
$ cat .lmd/index.lmd.json
{
    "root": "../",
    "output": "index.lmd.js",
    "modules": {},
    "main": "main"
}
```
Also you can manually create this file. `lmd create` is just small helper.

## 4. Let's add our modules

```bash
$ lmd up index --modules.main=js/main.js --modules.i18n=i18n/en.json --modules.name=tpls/name.html
info:
info:    Build `index` (.lmd/index.lmd.json) updated
info:
info:    These options are changed:
info:
info:      modules  {"main":"js/main.js","i18n":"i18n/en.json","template":"tpls/name.html"}
info:
```

You can manually edit this file. `lmd up(date)` is just small helper.

## 5. Let's tweak a bit

Disable ie optimisations! Enable verbose logs, warnings and module compression!

```bash
$ lmd up index --no-ie --warn --log --pack --no-lazy
info:
info:    Build `index` (.lmd/index.lmd.json) updated
info:
info:    These options are changed:
info:
info:      ie    false
info:      warn  true
info:      log   true
info:      pack  true
info:      lazy  false
info:
```

## 6. Time to build LMD Package!

```bash
$ lmd build index
info:    Building `index` (.lmd/index.lmd.json)
info:    Writing LMD Package to index.lmd.js
```

## 7. Let's start HTTP server and see results

To run `http-server` install it - `$ npm install http-server -g` 

```bash
$ http-server
Starting up http-server, serving ./ on port: 8080
http-server successfully started: http://localhost:8080
Hit CTRL-C to stop the server
```

Browse `http://localhost:8080` to see the result.

## 8. Let's start LMD Watcher

```bash
$ lmd watch index
info:    Now watching 4 module files. Ctrl+C to stop
info:    Rebuilding...
info:    Writing LMD Package to index.lmd.js
```

## 9. Change i18n/en.json a bit...

And voila! LMD Watcher automatically rebuilds your index.lmd.js file

```bash
info:    Change detected in en.json at Thu Oct 25 2012 22:11:19 GMT+0600 (ALMT) Rebuilding...
info:    Writing LMD Package to index.lmd.js
```

## 10. You can use mixins to create multiply builds with only few configs

```bash
$ cat .lmd/ru.lmd.json
{
    "root": "../i18n/",
    "modules": {
        "i18n": "ru.json"
    }
}

$ cat i18n/ru.json
{
    "name": "Ваше имя #"
}
```

## 11. add +mixin+another_mixin... and change output

```bash
$ lmd build index+ru --output=index-ru.lmd.js
info:    Building `index` (.lmd/index.lmd.json)
info:    Extra mixins ./ru.lmd.json
info:    Writing LMD Package to index-ru.lmd.js
```

## 12. Doubt the result of a build? 

You can make "dry-build" with `lmd info`

```bash
$ lmd info index+ru --output=index-ru.lmd.js --deep
```

And LMD info will print detailed report

```bash
info:    
info:    LMD Package `index` (.lmd/index.lmd.json)
info:    
info:    Basic build with `en` locale by default
info:    
info:    Modules (3)
info:    
info:    name depends type   lazy greedy coverage sandbox 
info:    main ✘       plain  ✘    ✘      ✘        ✘       
info:    i18n ✘       json   ✘    ✘      ✘        ✘       
info:    name ✘       string ✘    ✘      ✘        ✘       
info:    
info:    Module Paths, Depends and Features
info:    
info:    main  <- /lmd/examples/demos/getting_started/js/main.js
info:     +-i18n
info:     +-name
info:    
info:    i18n  <- /lmd/examples/demos/getting_started/i18n/ru.json
info:    name  <- /lmd/examples/demos/getting_started/tpls/name.html
info:    
info:    Flags
info:    
info:    ie    ✘
info:    pack  ✔
info:    lazy  ✘
info:    
info:    Paths
info:    
info:    root      /lmd/examples/demos/getting_started/
info:    output    /lmd/examples/demos/getting_started/index-ru.lmd.js
info:    www_root  ✘
info:    
```

## 13. You can run watch with mixins too

```bash
$ lmd watch index+ru --output=index-ru.lmd.js
```

Browse demo [getting_started](https://github.com/azproduction/lmd/tree/master/examples/demos/getting_started) for that project.
See also [Bash/zsh completion](https://github.com/azproduction/lmd#bashzsh-completion).