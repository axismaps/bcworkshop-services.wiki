The sidebar in both the services and process map is controlled by a template system that allows you to change and add new data to the sidebar. The template system has 3 main functions:
1. Define the query that selects the data
2. Set the styling around the data to be displayed
3. Insert the values returned by the query into the template

The template is stored in **js/template/.js** and looks something like this:

```js
var template = [
	{
		"query" : "SELECT description FROM neighborhoods",
		"header" : "",
		"style" : [
			{
				"data" : "description",
				"format" : "<p><i>||data||</i></p>"
			}
		],
		"footer" : ""
	}
];
```

The block of code between **{** and **}** defines a single block of content in the sidebar (in this case the neighborhood description).
- The _query_ defines the SQL query to retrieve the data from the database.
- The _header_ and _footer_ display HTML code to display at the start and end of the content block.
- The _style_ object contains how the retrieved data will be formatted including the column name (_data_) and the HTML code to place around it (_format_).

## Query basics
asdflkajsdf

```js
{
	"query" : "SELECT council, councilper FROM neighborhoods INNER JOIN city_council ON ST_WITHIN( ST_CENTROID( neighborhoods.geom ), city_council.geom )",
	"header" : "<div><h3><i class='fa fa-info-circle'></i> Key Facts</h3><table>",
	"style" : [
		{
			"data" : "council",
			"format" : "<p><a href=\"http://dallascityhall.com/government/citycouncil/district||data||/Pages/default.aspx\"><b>City Council District ||data||</b></a></p>"
		},
		{
			"data" : "councilper",
			"format" : "<h5>Councilperson:</h5><p>||data||</p>"
		}
	],
	"footer" : "</div>"
}
```

> **IMPORTANT:** All queries in the template system will have ` WHERE neighborhoods.id = <id value>` appended to the end and **MUST be from or join the neighborhoods table**.

## Header / footer

## ||data||