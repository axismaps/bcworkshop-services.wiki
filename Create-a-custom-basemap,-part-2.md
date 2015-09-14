Now that we know the basics of Mapbox and CartoCSS, we will move on to editing the style sheets to create our custom style. When finished, we will upload the style to Mapbox, edit the map id in our `tiles.js` file, and preview the results in the POP neighborhood services map.

[insert image of final basemap in the services UI]

##Style

Tab to the `style` CartoCSS stylesheet. Here we're going to add some muted colors, new fonts that correspond to the map interface, and a subtle map texture to the map background.

The color palette is near the top of the sheet. Scroll down the sheet and see how they are used, often by mixing them together. Search using `Command+F` on a variable name to see exactly where it is applied.

* `@fill4` is mixed with other colors in the `#landuse` and `#landuse_overlay` styles and in the shadow in the `#water` style. Change it to light blue `#b1c67d`

* Add a new green color for natural areas `@natural: #84b400;`

* Apply the `@natural` color to `#landuse_overlay` with `polygon-fill: mix(@land,@natural,80%);`

* Strengthen the text color a bit by changing it to `@text: #666;`

* The color for `#water` is actually made of two polygons on top of each other using attachments. Change the color of the lower polygon called `::shadow` to `polygon-fill: @fill4;`. This will make water features stand out better.

* Notice how we lose the `#landuse_overlay` color at zoom 15 and above. Find this style rule and comment the line out with double forward slashes, like this: `//[zoom>=15] { polygon-fill:mix(@land,@fill4,95); }`