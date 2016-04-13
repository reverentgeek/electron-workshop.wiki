With Node.js, a good text editor, and some basic Web skills, Electron.js makes it easy to start creating cross-platform desktop applications! 

### Install required software (if you haven't already)

1. Install [Node.js](https://nodejs.org)
1. Install [Visual Studio Code](http://code.visualstudio.com)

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
npm init
```

### Install Electron

```
npm install --save electron-prebuilt
```

### Open Project in Visual Studio Code

1. Launch Visual Studio Code
1. Click File -> Open...
1. Browse to project folder and click Open

### Create main.js

Add a file named `main.js` with the following:

```
"use strict";

const electron = require( "electron" );
const app = electron.app;
const BrowserWindow = electron.BrowserWindow;

let mainWindow = null;

app.on( "window-all-closed", function() {
	if ( process.platform !== "darwin" ) {
		app.quit();
	}
} );

app.on( "ready", function() {
	mainWindow = new BrowserWindow( { width: 800, height: 600 } );
	mainWindow.loadURL( "file://" + __dirname + "/index.html" );

	mainWindow.on( "closed", function() {
		mainWindow = null;
	} );
} );
```

### Create index.html

Create a file named `index.html` with the following:

```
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

Add a "start" script to npm `scripts`.

```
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
