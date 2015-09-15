Follow the steps below to add new boundaries (such as new city boundaries) to the services map.

**Note:** The boundaries must be already in shapefile format for these steps to work.

### 1. Reproject the shapefile into the WGS 84 projection (EPSG:4326)  
1.1 Load shapefile into QGIS using 'Add Vector Layer' on the sidebar  
![Add Vector Layer](images/qgis1.png)  

1.2 Click on "Browse" on the Dataset line. Navigate and open the `.shp` file that is to be imported. Then click 'Open'  
![Adding a Dataset](images/qgis2.png)  

1.3 The shape file should now be loaded and displaying onscreen.  

1.4 Right click on the shape file in the layer menu and choose "Save As..."

>Double-clicking on the layer name will open the layer properties. The General tab displays the Coordinate Reference System (CRS) of the file. QGIS may not recognize all CRSs. However, the associated .prj file will define the CRS. Open this file in a text editor to see the defined projection if QGIS cannot read it.

![layer - Save As](images/qgis3.png)  

1.5 The Layer Save menu should now be open  

1.5.1 Set the 'Format' to 'ESRI Shapefile' if it isn't already  
![Format to ESRI Shapefile](images/qgis4a.png)  

1.5.2 Choose the location and title to save as  
![Save as location](images/qgis4b.png)  

1.5.3 Click the "Browse" button in the CRS section - This will allow you to find the correct projection to save the Shape file as.
![Browse button for CRS](images/qgis4c.png)

1.5.4 Find the `WGS 84` projection (EPSG 4326). It can be found in the "Coordinate reference systems of the world" section under "Geographic Coordinate Systems" (which is in alphabetical order)
![WGS84 projection](images/qgis4d.png)
Click 'OK' once you have it selected.  

1.5.5 Leave everything else as default. Click 'OK' to save the new Shape File.  
![Saving new Shape file](images/qgis4e.png)

### 2. Use pgShapeLoader to upload to DB  
This step requires the OpenGeo Suite which is free and can be [downloaded from the website](http://boundlessgeo.com/solutions/opengeo-suite/download/). [Installation instructions are here](http://suite.opengeo.org/opengeo-docs/intro/installation/index.html).  
Visit the [pgShapeLoader website](http://suite.opengeo.org/opengeo-docs/dataadmin/pgGettingStarted/pgshapeloader.html?highlight=pgshapeloader) for a more indepth tutorial on uploading shape files using pgShapeLoader.

> An alternative method of uploading data to the DB is by using QGIS's DB Manager Plugin. See the detailed instructions [here](http://docs.qgis.org/2.0/en/docs/training_manual/databases/db_manager.html#importing-data-into-a-database-with-db-manager). The DB Manager offers a range of options for working with spatial databases, including adding, importing/exporting tables and writing SQL and PostGIS queries. 

2.1 Open pgShapeLoader. This is the initial screen. Click "View connection details..."   
![First screen for pgShapeLoader](images/pgshapeuploader1.png)   

2.2 Copy in all the database connection details  
![Connection Details](images/pgshapeuploader2.png)  
Click OK when done

2.4 Back at the Initial screen - Click "Add File"  

2.5 Navigate and select your Shape file - either double-click or click "Open"  
![Select a Shape File](images/pgshapeuploader3.png)  

2.6 pgShapeLoader now shows you the list of files to upload.  
![Import ready to go](images/pgshapeuploader4.png)  

2.7 Modify each field to match what is needed. Double-click on a field to edit it.  
For example, change the Table to "dallas_city_limits" and the SRID to match the projection defined in Step 1 (should be 4326 for this database).  
**NOTE:** The SRID MUST BE CORRECT or it will not work.  
![Modifications](images/pgshapeuploader4b.png)  

### 3. Add table name to JSON  

3.1 Navigate to and open `bcworkshop-services/js/layers.js` with a text-editor.

3.2 Add the new boundary to the list of layers. This needs to be in a very specific format. See the following picture for an example.  

3.3 JSON parameters:  
`table` - This needs to be the exact name of the table in the database that was created by pgShapeLoader.  
`name` - This can be any name you wish. This will be the name that displays in the layers control on the map.  
`default` - **true** - layer shows on first load of map | **false** - layer does not show on first load but is still in the layer control list  

3.4  
- There needs to be a comma after all the object blocks (i.e. after each `}` ) except for the very last one.  
- `table`, `name`, and `default` should all be enclosed with double-quotes.
- The `table` value and the `name` value should also be enclosed with double-quotes.
- True or false do not need to be quoted.

![JSON format for new layer](images/new-layer-json.png)

### 4. Change the default styling for the boundary layers

This step changes the styling for **all** the boundary layers in the map (including the zip codes, the school districts, etc..., but not the actual neighborhood boundaries).  

4.1 Navigate to and open `bcworkshop-services/js/init.js` with a text-editor.  

4.2 Find (roughly) lines 99-100. It should look like:

```javascript
    style : function( feature ) {
      return {
        color : '#ed2a24',
        fillOpacity : 0,
        pointerEvents : 'none'
      };
      }
```

4.3 Styling options
`color `- changes the line color  
`fillColor `- changes the fill (inside polygon lines) color, if not specified, then defaults to same as `color`  
`opacity `- changes the opacity of the line  
`fillOpacity `- changes the opacity of the fill alone  
`weight `- line thickness, 1 is default  
`pointerEvents` - don't change, this tells the browser not to accept mouse clicks or touch events on this particular set of polygons

4.4 Syntax  
A couple of rules about the syntax to use when changing styles for the boundaries.  

1. Each rule should be on it's own line, with a comma at the end.
1b. The last rule (e.g. `pointerEvents : 'none'` in the above code) should not have a comma after it.
2. Each rule is defined as `[style name] : [style property]`. The colon is important.
3. Colors should be in hexadecimal notation. Don't forget the `#` sign in front. They should also be quoted. Single or double quotes are fine, just use the same on both sides.
4. Opacity is specified on a 0-1 scale. 0.5 being 50% transparent. No need for quotes around the number.
5. Weight is the line thickness. Default is 1. No need for quotes around the number.