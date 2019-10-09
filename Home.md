Welcome to the TRUX-Ncrypter wiki!

There are two versions of this App.

## Web version
Web version is using `dev` branch.

Web version is using `express` as server framework. All the html, static files and api are sent from this server. This way, electron is used as a browser, one can still access the whole pages and apis from a normal browser. The cons for this app is that it's exposing all the things on one port in the server, it will also expose the credentials within the Network that you joined, for example, home WIFI. This is bad as people within the Network can still access your credentials.

## Offline version
Offline version is using `desk` branch.

Offline version is using IPC provided by electron api to communicate between renderer process(react) and main process(electron main). This way, no server will be started and it keeps the credential of the app.

To run a dev version:
```
npm run file-start
```
if doesn't work, use
```
npm run react-build
electron . 
```

To build:
```
npm run build
```

