## Debugging Render using the Chrome Dev Tools

### Update index.html

Add a button to index.html:

```
<h1>Hello from Electron!</h1>
<div id="info"></div>
<p><button id="clickme">Click Me</button></p>
<script src="./app.js"></script>
```

### Update app.js

Add a click handler to the "Click Me" button.

```
document.addEventListener( "DOMContentLoaded", function() {
  // ...previous code
  
  let btn = document.getElementById( "clickme" );
  btn.addEventListener( "click", function() {
    console.log( "I was clicked." );
  } );
} );
```

### Use Dev Tools

* Click on Sources


## Debugging Main Process with Visual Studio Code

### Configure Visual Studio Code

* Click Debug icon on left
* Click gear icon (open launch.json)
* Select Debug Environment: Choose "Node.js"
* Edit launch.json

```
"runtimeExecutable": "${workspaceRoot}/node_modules/.bin/electron",
```

* Set breakpoint in `main.js`
* Click Start or press `F5`