By starting with a Mapbox style, it's easy to create a customized basemap by editing its CartoCSS. Once the custom style is uploaded to your Mapbox account, adding it to the BC Workshop map is a matter of changing one line of code. To follow along below and create a custom basemap with BC 'look' suited for the POP interactive map, you'll need your Mapbox account credentials and the most recent version of [Mapbox Studio](https://www.mapbox.com/mapbox-studio/).

Look to Mapbox for more comprehensive set up, styling guides, and references:

Get started with MapBox Studio:
<https://www.mapbox.com/guides/getting-started-studio/>

Get stared with CartoCSS:
<https://www.mapbox.com/guides/getting-started-cartocss/#basic-cartoCSS>

CartoCSS styling guide (lots of good practical stuff):
<https://www.mapbox.com/guides/cartocss-in-studio/>

Carto Documentation (reference to all the properties):
<https://github.com/mapbox/carto/blob/master/docs/latest.md>

## Grab a clean copy of Mapbox Light

#### Open Mapbox Studio
Click the `Projects` tab and then click `+ New Project`. From the set of thumbnails showing the starter styles, choose `Mapbox Light`

![new_project](images/new_project.png)

#### Adjust a few of the project settings:

* `Name` and `Description` fields are used when browsing and sharing your files online.
* The `Center` field sets the default lat/long and zoom level. Press to unlock, pan and zoom the map to Dallas, and then re-lock the button.
* `Minzoom` and `Maxzoom` set the zoom range and can be set to their appropriate values.

![new_project](images/settings.png)

#### Save As

Save the project folder locally or to GitHub. No need to upload to Mapbox yet, as we still have a bunch of style changes to make.
 
## Get familiarized with Mapbox Studio

There are lots of pieces here, but the most frequently used components are:

1. `Layers` are the data sources included with mapbox-streets-v5, presented in the stacking order that they appear on the map. Click a layer to see a description and list of attributes.
1. `Style sheets` contain the rules that control the appearance of the map. Multiple sheets help to stay organized.
1. `Map`. The map reflects the sources and style rules applied. When a change is made, hit save to see a preview of the results.

The image below shows the three pieces and how they are connected. Here, the roads layer is referenced in the stylesheet with a series of style rules about how this data should be displayed on the map.

![new_project](images/interface.png)

The X-Ray feature is also very useful for its ability to show all of your data as vectors.

* Click features on the map to see their layer names and attributes.
* Helpful when you want to style something seen on the map but don't know what it's called. Conversely, gives a sense of what data is available to style when invisible on the map.

![new_project](images/xray.png)

## CartoCSS Super Basics

This is an example of a rule taken from the `roads` stylesheet in Mapbox Light:

    #road[zoom<11],
    #tunnel[zoom<11],
    #bridge[zoom<11] {
        line-color: @road;
        line-width: 0.5;
      [class='motorway'] {
        line-width: 1
      }
    }

In other words... draw the lines in the `#roads`, `#tunnel`, and `#bridge` datasources when the `zoom` level is `<11`. Apply the `line-color` defined in the variable called `@road` using a `line-width` of `0.5`. If the `#road`, `#tunnel`, or `#bridge` `class` attribute equals the value `'motorway'` use a `line-width` of `1` instead.

We can break this down into a few basic chunks helpful for learning Carto: