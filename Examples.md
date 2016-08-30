A bunch of examples demonstrating how to use `aliv`, from the CLI to a simple node module.

#### CLI - with inline arguments

```shell
$ aliv --port 9999 --pathIndex src --only src
```

#### CLI - with .alivrc file

```shell
$ aliv
```

```js
{
  "port": 9999,
  "pathIndex": "src",
  "only": src 
} 
```

#### Node module

```js
"use strict";

// pull the dependency
const Aliv = require('aliv');

// start server
let _aliv new Aliv({quiet: true});
_aliv.start();

_aliv.on('client-connected', () => {
  // client connected
});

_aliv.on('file-changed', (info) => {
  // file changed, info.path
});

_aliv.on('browser-open', (info) => {
  // browser open called
});

_aliv.on('reload', () => {
  // reload called
});
```

#### Gulp - using aliv's watcher

```js
"use strict";

const gulp = require('gulp');

// pull the dependency
const Aliv = require('aliv');

// grab the instance of the server
let _aliv = new Aliv(); 

gulp.task('default', () => {
    // when the user runs 'gulp', we start the server  
	_aliv.start({quiet: true, port: 1234});

    // we reload all the browsers after 3 seconds
	setTimeout(() => {             
		_aliv.reload();
	}, 3000);
});
```

#### Gulp - using gulp's watcher

```js
"use strict";

const gulp = require('gulp');

// pull the dependency
const Aliv = require('aliv');

// grab the instance of the server
let _aliv = new Aliv({watch: false}); 

gulp.task('reload', () => {
  // reload the browsers
  _aliv.reload();
});

gulp.task('default', () => {
    // when the user runs 'gulp', we start the server  
	_aliv.start({quiet: true, port: 1234});

    // we call the 'reload' task everytime a css, js or html changes - based on gulp's implementation
	gulp.watch(['**/*.js', '**/*.css', '**/*.html'], ['reload']);
});
```