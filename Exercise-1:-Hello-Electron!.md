There are several "boilerplate" projects that provide a great framework for building Electron apps. However, starting with a boilerplate can be overwhelming, because you are having to learn both Electron and the boilerplate project at the same time. 

In my opinion, it's better to start by simply learning Electron. Then, once you have a good foundation in Electron, you will better understand the challenges these boilerplate projects solve.

### Install required software (if you haven't already)

1. Install [Node.js](https://nodejs.org)
1. Install [Visual Studio Code](http://code.visualstudio.com)
1. Optional: [Git](https://git-scm.com/)

### Create a new Node.js project folder

1. Open Terminal / Command Window
1. Change current directory to your Documents or where you store software projects
1. Create a new directory for the project

Mac: 

```
cd ~/Documents
mkdir electron-workshop
```

Windows: 

```
cd "%userprofile%\My Documents" 
md electron-workshop
```

### Initialize Node.js project

```
cd electron-workshop
npm init -y
```

> Note: `npm init` creates a new `package.json` file. It's okay to choose the defaults. You can edit the `package.json` later, if you wish.

### Install Electron

```
npm install --save-dev electron --verbose
```
> Note: Every `npm install` in these exercises should be run from command line, from the root of your project directory.

#### Question: Does Electron support JavaScript async/await?

Not yet (as of August 1, 2017). However, you can install the latest beta that _does_ support async/await.

```
npm install --save-dev electron@beta --verbose
```

### Open Project in Visual Studio Code

1. Launch Visual Studio Code
1. Click File -> Open...
1. Browse to project folder and click Open

### Create main.js

Add a file named `main.js` with the following:

```javascript
const electron = require( "electron" );
const { app, BrowserWindow } = electron;

let mainWindow = null;

app.on( "window-all-closed", () => {
    if ( process.platform !== "darwin" ) {
        app.quit();
    }
} );

app.on( "ready", function() {
    mainWindow = new BrowserWindow( { width: 800, height: 600 } );
    mainWindow.loadURL( `file://${ __dirname }/index.html` );

    mainWindow.on( "closed", function() {
        mainWindow = null;
    } );
} );
```

### Create index.html

Create a file named `index.html` with the following:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Hello Electron</title>
</head>
<body>
    <h1>Hello from Electron!</h1>	
</body>
</html>
```

### Update package.json

Update the `main` and add a "start" script to `scripts`.

```json
  "main": "main.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "electron ."
  },
```

### Launch the Application

From the Terminal / Command window, run:

```
npm run start
```

## Bonus: Gracefully load HTML content

The `BrowserWindow` has a number of other events, including one named `ready-to-show`. This event is fired when the DOM has finished rendering. You can delay showing the window until the DOM has finished to ensure the user does not see any unstyled content. Your code might look something like this:

```javascript
app.on( "ready", () => {
    mainWindow = new BrowserWindow( { width: 800, height: 600, show: false } );
    mainWindow.loadURL( `file://${ __dirname }/index.html` );
    mainWindow.once( "ready-to-show", () => {
        mainWindow.show();
    } );
    mainWindow.on( "closed", () => {
        mainWindow = null;
    } );
} );
```
