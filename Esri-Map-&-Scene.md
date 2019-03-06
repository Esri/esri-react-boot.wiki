## Maps and Scenes

The `src/components/esri/map/Map.js` file is a boilerplate component for launching an Esri ArcGIS JS API run 2D map or 3D scene. 

Out of the box, the Map component can deliver a 2D MapView, WebMap, 3D SceneView or WebScene.

For information on the ArcGIS JS API please visit: https://developers.arcgis.com/javascript/

You can use the `public/config.json` file to include a map configuration into your application. Some example configurations:

```
"webSceneConfig": {
    "id": "[ITEM ID]"
},

"sceneConfig": {
    "basemap": "dark-gray-vector",
    "ground": "world-elevation"
},

"webMapConfig": {
    "id":  "[ITEM ID]",
    "extent": {
        "xmin": -9177811,
        "ymin": 4247000,
        "xmax": -9176791,
        "ymax": 4247784,
        "spatialReference": 102100
    }
},

"mapConfig": {
    "basemap": "dark-gray-vector",
    "zoom": 4,
    "center": [15, 65]
},
```

The Map component requires the `onMapLoaded`, `mapConfig` and `is3DScene` properties.
* **onMapLoaded** is a Redux action that will update the global store variable `loaded` to help you determine when the map is finished loading.
* **mapConfig** is the map configuration object that will be used to create the view.
* **is3DScene** is a boolean value that if true will load a SceneView or if false load a MapView.

Having an `id` property present in your map config object will determine if the map is a WebMap/WebScene.

An example Map component to rendered might look like this:

```
<Map
    onMapLoaded={this.props.mapLoaded}
    mapConfig={this.props.appConfig.sceneConfig}
    is3DScene={true}
/>
```

You have access to the component source so you can change the component to suit your needs. As is, the component provides two methods to include map specific setup and event handlers:
* `setupWidgetsAndLayers`
* `setupEventHandlers`

The SceneViewExample component shows how you can load a Scene View, include a Feature Layer and add a Layer List widget. The component follows this sample from the ArcGIS JS API reference page: 

https://developers.arcgis.com/javascript/latest/sample-code/featurelayer-queryextent/index.html

Note: some ES6 adjustments have been made to the sample code to preserve internal scope.