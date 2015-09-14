Now that we know the basics of Mapbox and CartoCSS, we will move on to editing the style sheets to create our custom style. When finished, we will upload the style to Mapbox, edit the map id in our `tiles.js` file, and preview the results in the POP neighborhood services map.

[insert image of final basemap in the services UI]

##Style

Tab to the `style` CartoCSS stylesheet. Here we're going to add some subtle color, add new fonts that correspond to those used in the map interface, and add a faint texture to the map background.

The grayscale color palette is near the top of the sheet. Scroll down to see how it is used, often by mixing colors together. Search using `Command+F` on a color variable name to see exactly where it is applied. Test the effects by quickly applying a dummy color, then follow the edits below:

* `@fill4` is mixed with other colors in the `#landuse` and `#landuse_overlay` styles as well as in the shadow in the `#water` style. Change the value to light blue `#b1c67d`

* Add a new green color for natural areas `@natural: #84b400;`

* Apply the `@natural` color to `#landuse_overlay` by using `polygon-fill: mix(@land,@natural,80%);`

* Strengthen the text color a bit by changing it to `@text: #666;`

* The color for `#water` is actually made of two polygons on top of each other using attachments. Change the fill color of the lower polygon called `::shadow` to `polygon-fill: @fill4;`. This will make water features stand out better.

* We no longer need to sample the `@water` color because there is no color mixing. Replace any occurrence of `@water` with `@fill4` to match rivers, canals, and streams (and text-halos) to the color of other water.

* Notice how the green `#landuse_overlay` color is replaced at zoom 15 and above. Find this style rule and comment out that line using double forward slashes, like this: `//[zoom>=15] { polygon-fill:mix(@land,@fill4,95); }`

* Finally, change the fonts defined in the variables at the top of the sheet `@sans: 'PT Sans Regular';` `@sans_bold: 'PT Sans Bold';` `@sans_italic: 'PT Sans Italic';` `@sans_bolditalic: 'PT Sans Bold Italic';`

We will edit label styles in the next section. Look in the fonts tab in Mapbox Studio to see a list of the fonts that Mapbox has on hand. Uploading your own fonts is possible, but because `tm2` upload size is a limitation, font files must be kept small.

## Labels

Scroll down the `labels` sheet to see how the basic text properties are used. `text-name` and `text-face-name` must be defined, whereas other text properties are symbolized with defaults.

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

