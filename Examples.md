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
new Aliv({quiet: true}).start();
```

#### Gulp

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