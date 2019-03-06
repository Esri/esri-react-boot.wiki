Authentication to an Esri Portal or AGOL is handled in `/src/components/AuthManger.js`.

## Setup Gated Authentication

To gate your app until the user is authenticated you only need to add the `portalUrl` property with valid URL to the `public/config.json` file.

## Setup On-Demand Authentication

To have a user authenticcate some time after the app is loaded, you can remove the `portalUrl` property from the `public/config.json` file. You can then call `this.props.checkAuth('[url]')` from any component connected to the `auth` reducer. An exapmle of this can be found in `src/components/Main.js`.

## AuthManager

This is a JS class that we attach to the window object so it can be referenced anywhere in app. We create the AuthManager in `src/App.js`, call it's startup method and immediately check for authentication. The `checkAuth` method runs through a Saga (`/src/redux/sagas/_auth.js`) asynchronously. If there is a `portalUrl` property present in the stored config object then we redirect to a login page that gates users from the application.

The AuthManager is currently required for an ArcGIS JS API app. The AuthManager is responsible for loading the JS API on startup.