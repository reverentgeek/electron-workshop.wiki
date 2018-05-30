Most of the code you create for an Electron application is for the Renderer (an instance of Chrome). As you iterate on changes and tweaks, it becomes tedious to close and relaunch your application to see every change. 

In this exercise, we will learn to use `electron-reload` to monitor our files for changes, and automatically refresh our UI without having to restart the application.

### Add `electron-reload` to project

```
npm install electron-reload electron-is-dev
```

### Modify main.js

Modify the top of `main.js` to include the following statements:

```javascript
"use strict";

const electron = require("electron");
const path = require("path");
const reload = require("electron-reload");
const isDev = require("electron-is-dev");
const { app, BrowserWindow } = electron;
let mainWindow = null;

if (isDev) {
	const electronPath = path.join(__dirname, "node_modules", ".bin", "electron");
	reload(__dirname, { electron: electronPath });
}
```

### Create app.js

Add a file named `app.js` with the following:

```javascript
document.addEventListener( "DOMContentLoaded", () => {
    const version = process.version;
    const e = document.getElementById( "info" );
    e.textContent = `I'm running Node.js version: ${ version }`;
} );
```

### Launch application (and leave running)

```
npm run start
```

### Update index.html

Change the HTML inside the `<body>` to the following:

```html
    <h1>Hello from Electron!</h1>
    <div id="info"></div>
    <script src="./app.js"></script>
```

> After saving index.html, does the application automatically refresh?

### Bonus: Make a change to `main.js`

> After making a change and saving `main.js` (e.g. change the BrowserWindow `width` value), does the entire Electron application automatically reload?
