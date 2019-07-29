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
+ `appName`