Sometimes in an Electron application we need to communicate between the Renderer and the Main Process. For example, we may want the Main Process to do some background work, such as generating a report, so that the Renderer UI remains responsive. 

In this exercise we will learn about Electron's IPC modules, which lets us send messages either asynchronously or synchronously between the Renderer and Main Process.

### Modify app.js

Add an instance of `ipcRenderer` to the top of `app.js`.

```
"use strict";
const ipc = require( "electron" ).ipcRenderer;
```

Modify the button click event to send a message to the Main Process.

```
	btn.addEventListener( "click", function() {
		console.log( "I was clicked." );
		ipc.send( "show-dialog", { message: "The button was clicked" } );
	} );
```

### Modify main.js

Add an instance of `ipcMain` and `dialog` to `main.js`, below `require( "electron" )`.

```
const ipc = electron.ipcMain;
const dialog = electron.dialog;
```

Add an event handler to the bottom of `main.js`.

```
ipc.on( "show-dialog", function( e, arg ) {
	let msgInfo = {
		title: "My App Alert",
		message: arg.message,
		buttons: [ "OK" ]
	};
	dialog.showMessageBox( msgInfo );
} );
```

Launch the application and click the "Click Me" button.

> Does the dialog box appear?