### Add `electron-reload` to project

```
npm install --save electron-reload
```

### Modify main.js

Add the following just below the other `require(...)` statements:

```
const reload = require( "electron-reload" );
reload( __dirname );
```

### Create app.js

Add a file named `app.js` with the following:

```
"use strict";

document.addEventListener( "DOMContentLoaded", function() {
	let version = process.version;
	let e = document.getElementById( "info" );
	e.textContent = "I'm running Node.js version: " + version;
} );
```

### Launch application (and leave running)

```
npm run start
```

### Update index.html

```
    <h1>Hello from Electron!</h1>
	<div id="info"></div>
	<script src="./app.js"></script>
```

> After saving index.html, does the application automatically refresh?
