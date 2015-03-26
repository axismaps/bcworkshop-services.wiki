Follow the steps below to add new boundaries (such as new city boundaries) to the services map.

**Note:** The boundaries must be already in shapefile format for these steps to work.

### 1. Reproject the shapefile into the WGS 84 projection (EPSG:4326)  
### 2. Use pgShapeLoader to upload to DB  
2.1 Initial screen  
![First screen for pgShapeLoader](images/pgshapeuploader1.png)  
Click "View connection details..."    
2.2 Connection Details  
![Connection Details](images/pgshapeuploader2.png)  
Import all the database connection details  
2.3 Click OK  
2.4 Back at the Main screen - Click "Add File"  
2.5 Select a Shape File  
![Select a Shape File](images/pgshapeuploader3.png)  
Navigate and select your Shape file - either double-click or click "Open"  
2.6 Import List  
![Import ready to go](images/pgshapeuploader4.png)  
2.7 Modify each field to match what is needed. Double-click on a field to edit it.  
For example, change the Table to "dallas_city_limits" and the SRID to match the projection defined in Step 1.  
![Modifications](images/pgshapeuploader4b.png)  
### 3. Add table name to JSON  
3.1 Navigate to and open `bcworkshop-services/js/layers.js`  
3.2 Add the new boundary to the list of layers. This needs to be in a very specific format. See following picture for an example.  
3.3 JSON parameters:  
`table` - This needs to be the exact name of the table in the database that was created by pgShapeLoader.  
`name` - This can be any name you wish. This will be the name that goes in the layers control on the map.  
`default` - **true** - layer shows on first load of map | **false** - layer does not show on first load but is in the layer control list  
3.4 There needs to be a comma after all the object blocks (i.e. after each `}` ) except for the very last one.  
![JSON format for new layer](images/new-layer-json.png)