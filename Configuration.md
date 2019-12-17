## config.json
The `/public/config.json` file can be used to define app options such as the Esri app ID (clientID) or a map configuration object. The `config.json` object is uploaded to the Redux store in the `/src/components/App.js` file.

## Example Config
```
{
    "appVersion": "0.0.1",

    "apiUrl": "api",
    "loginUrl": "api/auth/arcgis",
    "logoutUrl": "api/logout",
    "jsapiUrl": "https://js.arcgis.com/4.10/",
    "jsapiV4": true,

    "portalUrl": "[ Portal URL ]",
    "clientId": "[ App ID ]",

    "webSceneConfig": {
        "id": "[ Portal Item ID ]"
    }
}
```

`clientId` is required.

`portalUrl` is optional, if it is present then a login will be required before the App is loaded.