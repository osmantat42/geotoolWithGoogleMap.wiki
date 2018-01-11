## Using Google Map with Geotools.
The following code can be used to create a google map with Geotools.

```` String gMapStandartURL = "https://mt2.google.com/vt/lyrs=m&hl=en&x={x}&y={y}&z={z}&s=Ga";
            GoogleService service = new GoogleService("gMapStandart", gMapStandartURL);
            TileLayer gTileLayer = new TileLayer(service);
            this.jMapPane1.getMapContent().addLayer(gTileLayer);
````

***



![](https://github.com/osmantat42/geotoolWithGoogleMap/blob/master/GMapHyprid.png?raw=true)