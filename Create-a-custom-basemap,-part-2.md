Now that we know the basics of Mapbox and CartoCSS, we will move on to editing the style sheets to create our custom style. When finished, we will upload the style to Mapbox, edit the map id in our `tiles.js` file, and preview the results in the POP neighborhood services map.

##style.mss

Tab to the `style` CartoCSS stylesheet. Here we're going to add some subtle **color**, add new **fonts** that correspond to those used in the map interface, add a **building shadow** for a slight 3D effect, and add a faint **texture** to the map background.

####Colors

The grayscale color palette is near the top of the sheet. Scroll down to see how it is used, often by mixing colors together. Search using `Command+F` on a color variable name to see exactly where it is applied. Test the effects by quickly applying a dummy color, then follow the edits below:

* `@fill4` is mixed with other colors in the `#landuse` and `#landuse_overlay` styles as well as in the shadow in the `#water` style. Change the value to light blue `#b1c67d`

* Add a new green color for natural areas `@natural: #84b400;`

* Apply the `@natural` color to `#landuse_overlay` by using `polygon-fill: mix(@land,@natural,80%);`

* Strengthen the text color a bit by changing it to `@text: #666;`

* The color for `#water` is actually made of two polygons on top of each other using attachments. Change the fill color of the lower polygon called `::shadow` to `polygon-fill: @fill4;`. This will make water features stand out better.

* We no longer need to sample the `@water` color because there is no color mixing. Replace any occurrence of `@water` with `@fill4` to match rivers, canals, and streams (and text-halos) to the color of other water.

* Notice how the green `#landuse_overlay` color is replaced at zoom 15 and above. Find this style rule and comment out that line using double forward slashes, like this: `//[zoom>=15] { polygon-fill:mix(@land,@fill4,95); }`

* Change the building color across all zoom levels, using `polygon-fill: @land;`. Eventually, the background will be darker and buildings will reverse out and be more visible.

* Additionally, add a border and border color to the buildings, with `line-color: @fill2;` and `line-width: 0.5;`.

####Fonts

* Next, change the fonts defined in the variables at the top of the sheet `@sans: 'PT Sans Regular';` `@sans_bold: 'PT Sans Bold';` `@sans_italic: 'PT Sans Italic';` `@sans_bolditalic: 'PT Sans Bold Italic';`

>We will edit label styles in the next section. Look in the fonts tab in Mapbox Studio to see a list of the fonts that Mapbox has on hand. Uploading your own fonts is possible, but because `tm2` upload size is a limitation, font files must be kept small.

####Buildings shadow

* To create the shadow, we will style a duplicate of the buildings layer by making an attachment. Then, we will offset the attachment with a transformation. Be sure the attachment is higher in the stylesheet, which is read from top to bottom.

```
#building::offset {
    polygon-fill: mix(@fill3,@land,50);
    polygon-opacity: 0.3;
    polygon-geometry-transform: translate(2,2);
}
```

####Background texture

The texture is an image file that is repeated through any layer it is applied to, including the `map` layer. Graphically speaking, its only purpose is to break up large flat areas of the map and add some visual interest.

* First, add the image to a new folder called `img` inside your `tm2` style folder. We will reference that image in the stylesheet as follows:

```
background-image: url("img/PolarGranite.jpg");
background-image-opacity: 0.3;
```

* We can add the texture to other polygons on the map as well, such as all of the land features. This time we will use the property `polygon-pattern-file` instead because we're applying it to a data layer as opposed to the map layer.

```
polygon-pattern-file: url("img/PolarGranite.jpg");
polygon-pattern-opacity: 0.3;
polygon-pattern-comp-op: multiply;
```

##labels.mss

Scroll down the `labels` sheet to see how the basic text properties are used. Below, we'll change the **color, size, and font style** of some of the map labels.

* Many of the label styles apply to certain columns of the data (e.g., `localrank`) using selectors (i.e., filters). However, it's possible to apply styles to individual labels this way, too. Strengthen the "Dallas" label by using:

```
[name='Dallas'] {
  text-transform: uppercase;
  text-face-name: @sans_bold;
}
```

* The new font is a bit hard to read at the default size. In the `#waterway_label`, `#poi_label`, and `#road_label` code blocks, increase the text sizes to `text-size: 11;`.

* Cartographic convention says that water labels should mimic the flowing nature of water. Change all water labels to italic using `text-face-name: @sans_italic;`.

* Change the color of all water labels to blue, using a darkened version of the water fill color `text-fill: darken(@fill4, 35%);`

* Similarly, change the color of park labels to green. This requires singling out the `park` features with a selector, like this:

```
[maki='park'][scalerank<=2]{
    text-halo-fill: mix(@land,@natural,90%);
    text-fill: mix(@fill3,@natural,70%);
  }
```

##roads.mss

In the roads stylesheet, notice how CartoCSS attachments are used to stack road styles on top of each other. This creates a **"fill" color** for the interior of roads as well as a **"case"** that appears as a road border or edge. We'll leave most of these styles alone but adjust the **color and width** of some roads to make them more visible.

* To help the roads stand out better, darken the case color using `line-color: darken(@land, 8%);`

* In addition, widen the roads within the `street` and `street_limited` classes. Until they are wider, the darker casing actually pushes them closer to the background color.

```
[class='street'],
    [class='street_limited'] {
      [zoom>=13] { line-width: 1.0 }
      [zoom>=14] { line-width: 1.5; }
      [zoom>=15] { line-width: 2.0; }
      [zoom>=16] { line-width: 3.0; }
      [zoom>=17] { line-width: 3.5; }
      [zoom>=18] { line-width: 4.5; }
    }
```

* Similarly, widen the casings:

```
[class='street'],
    [class='street_limited'] {
      [zoom>=14] { line-width: 1.5 + @case; }
      [zoom>=15] { line-width: 2.0 + @case; }
      [zoom>=16] { line-width: 3.0 + @case; }
      [zoom>=17] { line-width: 3.5 + @case; }
      [zoom>=18] { line-width: 4.5 + @case; }
    }
```

## Final touches

* Darken landuse areas so they are distinguishable on the new background by using `polygon-fill: mix(@land,@fill3,85);`

* Move the landuse `[class='pitch']` with the other green colored landuse classes

* Comment out landuse `[class='sand'] or give it a new color.

* Darken aeroway lines (which are selected with `['mapnik::geometry_type'=2]`) across all zoom levels, with something like this `line-color: mix(@fill3,@land,50);`

* Add more street labels at the high zoom levels by reducing the length value of the line segments: `#road_label[len>500][zoom>=16], #road_label[zoom>=17]`.

## Upload and test

* In the settings panel, click the `Upload to Mapbox` button. Login to your Mapbox account, go to the styles tab, and copy the id of your new map style.

* Open `tiles.js` in a text editor and update the tileAddress with the new id. It should look something like this: `var tileAddress = 'https://{s}.tiles.mapbox.com/v4/[Mapbox id]/{z}/{x}/{y}.png?access_token=' + accessToken;`