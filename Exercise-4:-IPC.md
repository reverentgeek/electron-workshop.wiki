Sometimes in an Electron application we need to communicate between the Renderer and the Main Process. For example, we may want the Main Process to do some background work, such as generating a report, so that the Renderer UI remains responsive. 

In this exercise we will learn about Electron's IPC modules, which lets us send messages either asynchronously or synchronously between the Renderer and Main Process.

### Modify app.js

Add an instance of `ipcRenderer` to the top of `app.js`.

```javascript
const { ipcRenderer } = require( "electron" );
```

Modify the button click event to send a message to the Main Process.

```javascript
    btn.addEventListener( "click", e => {
        console.log( "I was clicked." );
        ipcRenderer.send( "show-dialog", { message: "The button was clicked" } );
    } );
```
> Note: "show-dialog" is simply the name of the channel we are sending and receiving messages. There is nothing special about this name. We can name these channels anything we want, as long as the names match in the Renderer and Main. If you're using a lot of different channels, you may want to create a module of channel name constants.

### Modify main.js

Add an instance of `ipcMain` and `dialog` to `main.js`.

```javascript
const { app, BrowserWindow, ipcMain, dialog } = electron;
```

Add an event handler to the bottom of `main.js`.

```javascript
ipcMain.on( "show-dialog", ( e, arg ) => {
    const msgInfo = {
        title: "My App Alert",
        message: arg.message,
        buttons: [ "OK" ]
    };
    dialog.showMessageBox( msgInfo );
} );
```

Launch the application and click the "Click Me" button.

> Does the dialog box appear?

### Bonus #1: Change the type of dialog window

Try changing the `type` property of the `msgInfo` object to "warning" or "error." See the [documentation](https://electronjs.org/docs/api/dialog#dialogshowmessageboxbrowserwindow-options-callback).

### Bonus #2: More buttons

Try adding more buttons and determine which button was clicked. 

### Bonus #3: Acknowledge a message asynchronously

After showing the message box, return a message back to the renderer. Hint: you'll need a separate channel, use `e.sender.send()` in `main.js`, and set up an `ipcRenderer.on( ... )` in your `app.js`.

### Bonus #4: Acknowledge a message synchronously

It is possible to send messages synchronously as well as asynchronously. Read the [ipcMain](https://electron.atom.io/docs/api/ipc-main/) documentation and see if you can create a synchronous message with `ipcRenderer.sendSync()` and `e.returnValue`.