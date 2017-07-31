After we've created our Electron application, we need a way to package it into a executable we can give to other people to use it.

In this exercise we will learn how to use `electron-packager` to create an application for each platform.

### Install `electron-packager`

```
npm install --save-dev electron-packager
```

### Update package.json

* Add a `productName` (this will be the name of your executable)
* Add scripts for packaging the application for different platforms

```
  "productName": "Electron Workshop",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "electron .",
    "package:osx": "electron-packager . --platform=darwin --arch=x64",
    "package:win64": "electron-packager . --platform=win32 --arch=x64",
    "package:win32": "electron-packager . --platform=win32 --arch=ia32",
    "package:linux": "electron-packager . --platform=linux --arch=x64"
  },
```

### Build a package

Mac:

```
npm run package:osx
```

Windows:

```
npm run package:win64
```

Read about more `electron-packager` [options](https://github.com/electron-userland/electron-packager/blob/master/usage.txt).
