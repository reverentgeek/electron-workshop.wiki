Every software development process needs good debugging tools. In this exercise, we will learn how to use the Chrome DevTools to inspect and debug our **Renderer** code, and Visual Studio Code's debugging tools to debug our **Main Process**.

## Debugging Renderer using the Chrome DevTools

### Update index.html

Add a button to index.html:

```html
<h1>Hello from Electron!</h1>
<div id="info"></div>
<p><button id="clickme">Click Me</button></p>
<script src="./app.js"></script>
```

### Update app.js

Add a click handler to the "Click Me" button.

```javascript
document.addEventListener( "DOMContentLoaded", () => {
    const version = process.version;
    const info = document.getElementById( "info" );
    info.textContent = `I'm running Node.js version: ${ version }`;

    const btn = document.getElementById( "clickme" );
    btn.addEventListener( "click", e => {
        console.log( "I was clicked." );
        console.log( e );
    } );
} );
```

### Update main.js

Add a call to `openDevTools()` after the call `loadURL()`

```javascript
    mainWindow.loadURL( `file://${ __dirname }/index.html` );
    if ( isDev ) {
        mainWindow.webContents.openDevTools();
    }
```

> You can also use `openDevTools( { detach: true } )` to launch the DevTools in a separate window.

### Launch application

```
npm run start
```

### Use Chrome DevTools

![Chrome DevTools](https://raw.githubusercontent.com/reverentgeek/electron-workshop/master/docs/electron-chrome-devtools.png)

* Click on Sources
* Click on `app.js`
* Add a breakpoint to `console.log( "I was clicked." );` (hint: click to the left of the line number)
* Click the "Click Me" button

> Does the script stop on the breakpoint?

> Under the "Scope" tab you should be able to inspect local variables `e` and `this`.

* Click "Step over next function call"

> Under the "Console" tab, you should see the message "I was clicked." output to the console.

## Debugging Main Process with Visual Studio Code

* Quit the Electron application

### Configure Visual Studio Code

![VS Code Debug Configuration](https://raw.githubusercontent.com/reverentgeek/electron-workshop/master/docs/electron-vs-debug-setup.png)

* Click Debug icon on left
* Click gear icon (open launch.json)
* Select Debug Environment: Choose "Node.js"
* Click "Add Configuration..."
* Click "Node.js: Electron Main"
* Change the `protocol` from "legacy" to "inspector" <-- **Very important!**
* Save the launch.json file

Your configuration should now look like:

Mac

```javascript
"type": "node",
"request": "launch",
"name": "Electron Main",
"program": "${workspaceRoot}/main.js",
"cwd": "${workspaceRoot}",
"runtimeExecutable": "${workspaceRoot}/node_modules/.bin/electron",
"runtimeArgs": [ "." ],
"protocol": "inspector"
```

Windows

```javascript
"type": "node",
"request": "launch",
"name": "Electron Main",
"program": "${workspaceRoot}/main.js",
"cwd": "${workspaceRoot}",
"runtimeExecutable": "${workspaceRoot}/node_modules/.bin/electron.cmd",
"runtimeArgs": [ "." ],
"protocol": "inspector"
```

### Debug Main.js

* Click the "Explorer" icon on the left
* Select the `main.js` file
* Set breakpoint in `main.js` on `mainWindow = new BrowserWindow( { width: 800, height: 600 } );` (hint: click to the left of the line number)
* Click Start or press `F5`

> You should be able to inspect local variables and see the call stack.

> You should be able to Step Over (`F10`) and Continue (`F5`).

### Bonus: Add Devtron to your DevTools

~~Go to the [Devtron](https://electron.atom.io/devtron/) documentation and learn how to add it to your DevTools!~~

Whoops, it appears Devtron is currently broken for Electron 2.0 😢 
