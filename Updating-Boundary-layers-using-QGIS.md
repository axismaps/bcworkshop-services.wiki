### 1. Load Shapefile into QGIS for editing  
1.1 Load shapefile into QGIS using 'Add Vector Layer' on the sidebar  
![Add Vector Layer](images/qgis1.png)  

1.2 Click on "Browse" on the Dataset line. Navigate and open the `.shp` file that is to be imported. Then click 'Open'  
![Adding a Dataset](images/qgis2.png)  

1.3 The shape file should now be loaded and displaying onscreen.  

### 2. Load Open Street Map tiles for easier reference (optional)
2.1 Click the **Plugins** -> **Manage and Install Plugins** menu item.

2.2 Scroll down to the **OpenLayers Plugin** and click **Install plugin** on the bottom right.

![Adding a Dataset](images/qgis-pluginsmanager.png)  

2.3 After the plugin is installed, close the **Plugins manager** and click the **Web** -> **OpenLayers Plugin** -> **OpenStreetMap** -> **OpenStreetMap** menu item. OSM will now be a layer on the main map. You may need to reorder the layers so that the shape file can be seen. Do this by click-dragging and the layer name in the **layer panel** and dragging down or up as needed. Up is on top.

### 3. Editing polygons
3.1 Click the **Toggle Editing** button on the toolbar. (If it's not visible, turn it on using the menus: **View** -> **Toolbars** -> **Digitizing**).

![Adding a Dataset](images/qgis-toggleediting.png)  

The polygons should now have a bunch of red `x's` on the border of each polygon (see image below). These are the nodes that the polygon is made up of.

![Adding a Dataset](images/qgis-toggleediting-mapview.png)  

3.2 Next, click the **Node tool** on the toolbar and then click on the polygon you wish to edit. The red `x's` should now turn into red squares.

![Adding a Dataset](images/qgis-nodetool.png)  

3.3 Click and drag on any square to move it to a new location. The lines and square will turn blue to let you know you are modifying that node and those lines. `Ctrl-z` (or `Command-z` on a Mac) will undo the move if you need.

![Adding a Dataset](images/qgis-editing.png)  

3.4 Click the **Toggle Editing** tool to stop editing. It will ask you whether you want to save the changes to the shape file permanently. Click **Save** if you do, or click **Discard** if you want to revert all your changes from this edit session (a useful way to start over).

### 4. Creating a new polygon
4.1 Use the **Add Feature** tool in the **Digitizing** toolbar to add new Features.

![Adding a Dataset](images/qgis-addfeature.png)  

4.2 Draw the feature by clicking a series of points on the map. If you make a mistake, keep going and edit the node later (see Section 3 above). Right click to finish the polygon.

4.3 After you finish the polygon, QGIS will ask you to fill in the feature attributes. You will only need to fill in those attributes that are not related to size/area/length etc... (e.g. in the below screen, only fill in the `OBJECTID` and `CITY` fields).  
*Note:* You can find out what the other polygon's attributes are by right clicking the layer in the **Layer Panel** and clicking **Open Attribute Table**.  

![Adding a Dataset](images/qgis-featureattributes.png)  

4.4 Click the **Toggle Editing** button once you are finished and **Save** the changes.