### To run dev server:
```
npm run start
```
### To build 
```
npm run build
```
### Spec
1. Will expose a webserver on localhost:3001. 
2. Data stored in `app.getPath("userData") + 'db' + 'accounts'`.

`userData` = 
`appData`:
```
%APPDATA% on Windows
$XDG_CONFIG_HOME or ~/.config on Linux
~/Library/Application Support on macOS
```
+`appName`

3. Since this app will serve on localhost:3001, if you don't want other people within the same network as you to access your resources, please disable 'make this PC discoverable' option in your network settings.

For windows10: `Settings` -> `Network & Internet` -> `Wi-Fi` for wifi, `Ethernet` for cable -> your connection -> disable `Make this PC discoverable` 