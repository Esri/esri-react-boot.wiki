## Overview

```
esri-react-boot
.
├── public
│   ├── config.json
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
├── src
│   ├── components
│   │   ├── App.js
│   │   ├── LoadScreen.js
│   │   ├── Main.js
│   │   ├── UserAccount.js
│   │   └── esri
│   │       ├── auth
│   │       │   └── AuthManager.js
│   │       └── map
│   │           ├── Map.js
│   │           └── SceneViewExample.js
│   ├── redux
│   │   ├── index.js
│   │   ├── reducers
│   │   │   ├── auth.js
│   │   │   ├── config.js
│   │   │   └── map.js
│   │   ├── sagas
│   │   │   ├── _auth.js
│   │   │   ├── _config.js
│   │   │   └── index.js
│   │   └── store.js
│   ├── styles
│   │   ├── fonts
│   │   ├── fonts.css
│   │   ├── global.js
│   │   └── images
│   ├── services
│   │   ├── api.js
│   │   └── request.js
│   ├── utils
│   │   └── esriHelper.js
│   └── index.js
├── README.md
├── package-lock.json
├── package.json
└── registerServiceWorker.js
```
## Folders
The `public` and `src` folders are requirements for Create-React-App. You'll need to keep both folders directly under the root for the app to deploy correctly.

| File | Description |
| ------ | ------ |
| /public | The `public` folder includes the `index.html` file where our app will be compiled and delivered.We also use the `public` folder to hold our `config.json` file which will have predefined options for our app.|
| /public/index.html | The app `src` is compiled into this file and delivered to the browser. |
| /public/config.json | Use this file to define app options and configurations. |

### Index

| File | Description |
| ------ | ------ |
| /src/index.js | This is the app root |

### Components

| File | Description |
| ------ | ------ |
| /src | The `src` folder holds the source code for the app. |
| /src/components | The components folder will hold the React components of our project.|
| /src/components/esri | Folder for components that rely on the ArcGIS JS API. |
| /src/components/esri/auth/AuthManager.js | The AuthManager handles loading the ArcGIS JS API and running authentication|
| /src/components/esri/map/Map.js | The Esri map component for 2D/3D maps |
| /src/components/App.js | App entry point, we run config setup and authentication here |
| /src/components/Main.js | The main app file, all other components will likely flow into this one |
| /src/components/LoadScreen.js | A loading screen example |
| /src/components/UserAccount.js | An Esri user account menu example (built with Calcite-React) |

### Reducers
Please visit the Redux homepage (https://redux.js.org/) and the Redux-Saga Github (https://github.com/redux-saga/redux-saga) page from more info on these processes.

| File | Description |
| ------ | ------ |
| /src/redux | Folder for our reducers, sagas and store. |
| /src/redux/index.js | Combines the reducers into one output for the store|
| /src/redux/sagas | Folder for Redux sagas, includes an `index.js` file with a combine method for the sagas|
| /src/redux/store.js | Redux Store creation method, consumes reducer and saga index files. |

### Styles
Most component styles are contained within that component file via **styled-components**. There are a few exceptions though that are handled globally in this folder.

| File | Description |
| ------ | ------ |
| /src/styles/global.js | These styles are loaded globally via styled-components primarily to handle Esri widget map and widget overrides |
| /src/styles/fonts.css | Used to load fonts in the `fonts` folder, this is imported directly to `/src/index.js` |

### Services & Utils
| File | Description |
| ------ | ------ |
| /src/services/api.js | Some methods for running requests |
| /src/services/request.js | Make a request using fetch() |
| /src/utils/esriHelper.js | Some Esri Loader helper functions |


