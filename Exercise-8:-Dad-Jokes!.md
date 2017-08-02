Let's have a little fun creating an Electron application you can use to search for dad jokes!

### Install `axios`

We'll use `axios` to make REST API calls to the [ICanHazDadJoke](https://icanhazdadjoke.com/api) API service.

```
npm install --save axios
```

### Create `dadjokes.html`

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Dad Jokes</title>
</head>
<body>
    <h1>Dad Joke Generator</h1>
    <input type="text" id="searchBox" />
    <button id="search">Search</button>
    <ul id="results"></ul>
    <script src="./dadjokes.js"></script>
</body>
</html>
```
### Create `dadjokes.js`

```javascript
const axios = require( "axios" );
const jokeApi = axios.create( {
    baseURL: "https://icanhazdadjoke.com",
    headers: {
        Accept: "application/json"
    }
} );

document.addEventListener( "DOMContentLoaded", () => {
    const searchButton = document.getElementById( "search" );
    const searchText = document.getElementById( "searchBox" );
    const results = document.getElementById( "results" );
    const clearResults = () => {
        while ( results.firstChild ) {
            results.removeChild( results.firstChild );
        }
    };
    const displayJokes = jokes => {
        jokes.forEach( joke => {
            const li = document.createElement( "li" );
            li.appendChild( document.createTextNode( joke.joke ) );
            results.appendChild( li );
        } );
    };
    searchButton.addEventListener( "click", e => {
        jokeApi.get( "/search", {
            params: {
                term: searchText.value
            }
        } ).then( res => {
            clearResults();
            displayJokes( res.data.results );
        } );
    } );
} );
```

### Modify `main.js`

Change the file to load to `dadjokes.html`.

```javascript
    mainWindow.loadURL( `file://${ __dirname }/dadjokes.html` );
```

## Bonus: Style!

Add [Foundation](http://foundation.zurb.com/), [Bootstrap](http://getbootstrap.com/), [Pure](https://purecss.io/), [Base](http://getbase.org/), [Skeleton](http://getskeleton.com/), or some other nice CSS framework.

## Bonus 2: Front-end JS

Use your favorite front-end JavaScript framework, like [React](https://facebook.github.io/react/), [Angular](https://angularjs.org/), [Aurelia](http://aurelia.io/), [Vue](https://vuejs.org/), or good ol' [jQuery](https://jquery.com/)!