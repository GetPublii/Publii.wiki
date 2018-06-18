Before running an installer creation process make sure that front-end JS files are up to date. The best way to do it is running:

```
npm run prod
```

## For macOS

Run in the root directory:

```sh
npm run packager:osx
```
When the process will finish run:

```sh
gulp create-mac-installer
```

The **Publii.dmg** package will be created in the root directory.

## For Windows

Run in the root directory:

```sh
npm run packager:win
```
The **Publii-win32-x64** directory will be created during this process.

When process will finish - copy file **publii.iss** to that directory and open it with [Inno Setup](http://www.jrsoftware.org/isinfo.php).