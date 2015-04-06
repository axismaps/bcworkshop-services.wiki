The label layers used in this map are standard map tiles with transparent backgrounds. This means there isn't live data behind them and they will not respond to changes in the database. However, there are 3 major steps involved with creating or updating label layers:

1. Create the geographic layer that defines the label placement
2. Style the labels and upload them to Mapbox
3. Update the layers definition file in the app to point to the label tiles online

## Creating the label layer
Unfortunately the map rendering behind Mapbox isn't great at _simply_ placing labels on polygon features. Because the renderer generates map tiles, you'll often get duplicate labels on different tiles. However, we can get around this by creating our own layer that defines the label placement.

First, connect to the PostGIS database and load the table that you're going to be working with into QGIS.

![](image)

Next, generate polygon centroids (geographic center points) for the layer by going to **Vector -> Geometry Tools -> Polygon Centroids...**

1[](image2)

1. Load polygons
2. Create centroids
3. Modify centroids
4. Load into Mapbox Studio
5. Style and upload
6. Update layers.js