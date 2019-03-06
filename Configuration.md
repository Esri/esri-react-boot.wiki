## config.json
The `/public/config.json` file can be used to define app options such as the Esri app ID or a map configuration object. The `config.json` object is uploaded to the Redux store in the `/src/components/App.js` file.

```
class App extends Component {

  componentDidMount() {
    // When the component mounts call to get the config file
    this.props.fetchConfig();
  }

...
```

Once the App component mounts and calls for the config, it will wait until the config is available in the store before it loads Main. After this the config object is available to any component that is connected to the store.

## Example Config
```
{
    "appVersion": "0.0.1",

    "apiUrl": "api",
    "loginUrl": "api/auth/arcgis",
    "logoutUrl": "api/logout",
    "jsapiUrl": "https://js.arcgis.com/4.10/",
    "jsapiV4": true,
    "loginWithPopup": false,

    "portalUrl": "[ Portal URL ]",
    "appId": "[ App ID ]",

    "webSceneConfig": {
        "id": "[ Portal Item ID ]"
    },

    "featureURLs": [
        "[ Feature Service URL ]"
    ]
}
```

`jsapiUrl, jsapiV4, loginWithPopup, appId` are required properties by the AuthManager.

`portalUrl` is optional, if it is present then the AuthManager will require a login before the App is loaded.