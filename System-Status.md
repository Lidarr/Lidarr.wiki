**Endpoint: "/system/status"**

## GET ##

##### Summary #####
Returns system status

##### Parameters ######

*None*

##### Response #####
```JSON
{
    "version": "0.5.0.808",
    "buildTime": "2019-04-08T18:46:22Z",
    "isDebug": false,
    "isProduction": true,
    "isAdmin": false,
    "isUserInteractive": false,
    "startupPath": "/app/lidarr",
    "appData": "/config",
    "osName": "ubuntu",
    "osVersion": "18.04",
    "isMonoRuntime": true,
    "isMono": true,
    "isLinux": true,
    "isOsx": false,
    "isWindows": false,
    "isDocker": true,
    "mode": "console",
    "branch": "nightly",
    "authentication": "basic",
    "sqliteVersion": "3.22.0",
    "migrationVersion": 29,
    "urlBase": "",
    "runtimeVersion": "5.18.1.0",
    "runtimeName": "mono",
    "startTime": "2019-04-10T22:40:41.832747Z"
}
```