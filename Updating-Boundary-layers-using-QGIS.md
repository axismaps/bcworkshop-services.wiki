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