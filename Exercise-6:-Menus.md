Electron automatically creates generic menus for us by default. However, if we need to add our own menus, we'll have to build all the menus ourselves. In this exercise, we learn that Electron gives us a lot of helpful shortcuts in the form of `types` and `roles` that behave how we expect on each platform.

## Create `menus.js`

* Add a new file named `menus.js` to the project with the following content:

```javascript
const { app, Menu } = require( "electron" );
const isDev = require( "electron-is-dev" );

const buildMenu = () => {
    const template = [];

    // If running on macOS, create a standard App menu
    if ( process.platform === "darwin" ) {
        template.push( {
            label: app.getName(),
            submenu: [
                { role: "about" },
                { type: "separator" },
                { role: "services", submenu: [] },
                { type: "separator" },
                { role: "hide" },
                { role: "hideothers" },
                { role: "unhide" },
                { type: "separator" },
                { role: "quit" }
            ]
        } );
    }
    // Create an Edit menu
    template.push( {
        label: "Edit",
        submenu: [
            { role: "undo" },
            { role: "redo" },
            { type: "separator" },
            { role: "cut" },
            { role: "copy" },
            { role: "paste" },
            { role: "pasteandmatchstyle" },
            { role: "delete" },
            { role: "selectall" }
        ]
    } );

    // If running in Dev mode, enable Reload, DevTools, etc.
    if ( isDev ) {
        template.push( {
            label: "View",
            submenu: [
                { role: "reload" },
                { role: "forcereload" },
                { role: "toggledevtools" },
                { type: "separator" },
                { role: "resetzoom" },
                { role: "zoomin" },
                { role: "zoomout" },
                { type: "separator" },
                { role: "togglefullscreen" }
            ]
        } );
    }
    // Build a menu from the array of menu items
    const menu = Menu.buildFromTemplate( template );

    // Set the
    Menu.setApplicationMenu( menu );
};

// Export the function so it's available to the rest of the app using require( "./menus" )
module.exports = {
    buildMenu
};
```

### Modify `main.js`

Next, we need to modify `main.js` to use the new `menus.js` module we just created.

Add to the top of `main.js`:

```javascript
const menus = require( "./menus" );
```

Add to the `app.on( "ready" )` function:

```javascript
    menus.buildMenu();
```

Now start the application.

```
npm run start
```

> You should see the App menu if you are on macOS, and Edit and View menus.

## Add a Custom Menu

Whew! That's a lot just to get some of the standard menus in place! Next step is to add our custom menu items.

### Modify `menus.js`

Add `shell` to the objects we are pulling out of the Electron API.

```javascript
const { app, Menu, shell } = require( "electron" );
```

Add a new Help menu to the `buildMenu()` function.

```javascript
    template.push( {
        role: "help",
        submenu: [ {
            label: "Take me to Google",
            accelerator: "CmdOrCtrl+G",
            click() {
                shell.openExternal( "https://google.com" );
            }
        } ]
    } );
```

Save and run the Electron application.

> You should see a Help menu with "Take me to Google". Try clicking the menu item, and try using the keyboard shortcut.

## Bonus: Global Shortcuts

On macOS, keyboard shortcuts like Cut (Cmd+X), Copy (Cmd+C), and Paste (Cmd+V) will not work unless those menu items are defined. However, there is a way to add "global" shortcuts to Electron that will work anywhere in your application. Read more about [keyboard shortcuts](https://electron.atom.io/docs/tutorial/keyboard-shortcuts/) and implement your own global shortcut.