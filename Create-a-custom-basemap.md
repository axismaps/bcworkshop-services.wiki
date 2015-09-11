By starting with a Mapbox style, it's easy to create a customized basemap. Once the custom style is uploaded to your Mapbox account, adding it to the BC Workshop map is a matter of editing one line of code. To follow along below, you'll need your Mapbox account credentials and the most recent version of [Mapbox Studio](https://www.mapbox.com/mapbox-studio/).

## Grab a clean copy of Mapbox Light

1) Open Mapbox Studio, click the `Projects` tab and then click `+ New Project`. From the set of thumbnails showing the starter styles, choose `Mapbox Light`

![new_project](images/new_project.png)

2) Adjust a few of the project settings:

* `Name` and `Description` fields are used when browsing and sharing your files online.
* The `Center` field sets the default lat/long and zoom level. Press to unlock, pan and zoom the map to Dallas, and then re-lock the button.
* `Minzoom` and `Maxzoom` set the zoom range and can be set to their appropriate values.

![new_project](images/settings.png)

3) Save As

Save the project folder locally or to GitHub. No need to upload to Mapbox yet, as we still have a bunch of style changes to make.
 
## Get familiarized with the Mapbox Studio interface

There are lots of pieces here, but the main components you'll be looking at are:

1. `Layers` are the data sources included with mapbox-streets-v5, presented in the stacking order that they appear on the map. Click a layer to see a description and list of attributes.
1. `Style sheets` contain the rules that control the appearance of the map. Multiple sheets help to stay organized.
1. `Map`. The map reflects the sources and style rules applied. When a change is made, hit save to see a preview of the results.

The image below shows the three pieces and how they are connected. Here, the roads layer is referenced in the stylesheet with a series of style rules about how this data should be displayed on the map.

![new_project](images/interface.png)




