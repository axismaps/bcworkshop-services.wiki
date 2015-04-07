The label layers used in this map are standard map tiles with transparent backgrounds. This means there isn't live data behind them and they will not respond to changes in the database. However, there are 3 major steps involved with creating or updating label layers:

1. Create the geographic layer that defines the label placement
2. Style the labels and upload them to Mapbox
3. Update the layers definition file in the app to point to the label tiles online

## Creating the label layer
Unfortunately the map rendering behind Mapbox isn't great at _simply_ placing labels on polygon features. Because the renderer generates map tiles, you'll often get duplicate labels on different tiles. However, we can get around this by creating our own layer that defines the label placement.

First, connect to the PostGIS database and load the table that you're going to be working with into QGIS.

![](images/centroids-0.png)

Next, generate polygon centroids (geographic center points) for the layer by going to **Vector -> Geometry Tools -> Polygon Centroids...**. This process will create a shapefile so make sure you save it to a directory you can access later.

![](images/centroids-1.png)

Click close and view your results. You may notice that a few of the points are not in the _optimal_ position to convey the meaning of the labels. Centroids are generated automatically based on the 4-corner bounding box of a polygon and can often end up outside of the polygon entirely.

![](images/centroids-2.png)

We'll want to edit the position of a few points to get them in the correct position to label. Click the **Edit** button (1) to start editing and then select the **Move Features** tool (2).

![](images/centroids-3.png)

Then just click and drag the points until they're in your preferred position. When you're finished, click the **Edit** button again and be sure to save your edits.

![](images/centroids-4.png)

## Mapbox Studio
Mapbox Studio is where we will take the shapefile that we just created and render the map tiles that can be loaded into the map.

The first step is to take the shapefile we created and turn it into a datasource that Mapbox Studio can work with. After opening the application, click on **Projects** (1), then **New project** (2).

![](images/mapbox-0.png)

Click on **Blank source** to create a new data source.

![](images/mapbox-1.png)

Click on **New layer** then click on **Browse** and select the shapefile you created in QGIS. _You can use the magnifying glass tool to automatically zoom to the area of interest on the shapefile_. Click **Done** to save the datasource.

![](images/mapbox-2.png)

Click **Save** to save your source file then click **Settings**.  Give your datasource a meaningful name and description. Set the minzoom to **10** and the maxzoom to **16**.

![](images/mapbox-3.png)

Click **Save** again then click **Settings** again. Click **Upload to Mapbox** (1) to save your data online. Once the upload is complete, go back to settings and click **Create style from source** (2).

![](images/mapbox-4.png)

Paste this code in the style window:

```
#council_centroids {
  text-name: [district];
  text-face-name: 'Source Sans Pro Semibold';
  text-size: 16px;
  text-halo-radius: 2;
}
```

Replace `#council_centroids` with the name of the layer and `district` with the name of the field to use for labeling. Also, delete the default `Map` block of code to create a transparent background.

![](images/mapbox-5.png)

Click settings and **Upload to Mapbox** and ensure the maxzoom is set to 22.

![](images/mapbox-6.png)

Copy the **Map ID** to use in the final step.

![](images/mapbox-7.png)

## Updating Layers Definition
The final step is to add the location of the tiles on Mapbox to the layer definition file that tells the map what to load. A single layer is defined like this:

```json
{
	"table" : "city_council",
	"name" : "City Council Districts",
	"default": false
}
```

This block of code defines the _table_ that stores the data, the _name_ that displays in the layer list, and whether the layer is loaded by _default_.

We're going to add an additional line that tells the map to look for labels. Add a new line between `name` and `default` that looks like this:

```json
"labels" : 'https://{s}.tiles.mapbox.com/v4/bcworkshop12.fd1a0343/{z}/{x}/{y}.png?access_token=' + accessToken,
```

Replace `bcworkshop12.fd1a0343` with the **Map ID** created in Mapbox studio. The `accessToken` is our Mapbox token that is stored in the `tiles.js` file (not public on Github) but you can include it in this file.

> **IMPORTANT:** Make sure this line ends in a comma to separate it from the next line below.

Now when you load the layer in the map, the labels layer will be loaded as well.