The sidebar in both the services and process map is controlled by a template system that allows you to change and add new data to the sidebar. The template system has 3 main functions:

1. Define the query that selects the data
2. Set the styling around the data to be displayed
3. Insert the values returned by the query into the template

The template is stored in **js/template.js** and looks something like this:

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
Each template section starts with a query that retrieves the data to be used in that block of content. When planning your query:

1. Make sure you're selecting **ONLY** the data (attributes / columns) that will be used in the other parts of the template. Unnecessary columns (_especially_ geom) will slow things down.
2. Ensure your query returns results for just a single neighborhood and test your query with ` WHERE neighborhoods.id = <id value>` appended to be sure (see note below).
3. Multiple results for a neighborhood (e.g., neighborhood organizations) are supported and will display sequentially (but without header / footer).


Here's an example showing the city council section in the template:
```js
{
	"query" : "SELECT council, councilper FROM city_council INNER JOIN neighborhoods ON ST_WITHIN( ST_CENTROID( neighborhoods.geom ), city_council.geom )",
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

Breaking down the query:

`SELECT council, councilper FROM city_council`: Selects just the **council** and **councilper** columns from the **city_council** table. Both of these attributes appear as **data** in the style object.

`INNER JOIN neighborhoods ON`: The query must reference **neighborhoods** so it can be filtered based on it's neighborhood ID. Everything that follows `ON` defines how the two tables are matched.

`ST_WITHIN( ST_CENTROID( neighborhoods.geom ), city_council.geom )`: This is the spatial query that matches neighborhoods with the council districts that fall within. It has two parts:

1. `ST_CENTROID( neighborhoods.geom )` creates a point from the centroid (geographic center) of the neighborhood polygon.
2. `ST_WITHIN( ..., city_council.geom )` matches that newly created point with the city council district it falls _within_.

> **IMPORTANT:** All queries in the template system will have ` WHERE neighborhoods.id = <id value>` appended to the end and **MUST be from or join the neighborhoods table**.

## Header / footer
The header and footer sections allow you to define the code that wraps around _all_ the content returned by this section of the template.

Here's an example from the ACS table in the template:

```js
{
	"query" : "SELECT acs.* FROM acs INNER JOIN neighborhoods ON acs.id = neighborhoods.id",
	"header" : "<div><h3><i class='fa fa-th-list'></i> Summary Stats</h3><table>",
	"style" : [
		{
			"data" : "pop2013",
			"format" : "<tr><td>Population</td><td>||data||</td></tr>"
		},
		{
			"data" : "popdens2013",
			"format" : "<tr><td>Population Density</td><td>||data||</td></tr>"
		},
		...
	],
	"footer" : "</table></div>"
}
```

1. Unless you specifically want to group this block of content with the proceeding / following blocks, wrap it in a `<div>` element by making sure `<div>` is the first thing in the header and `</div>` is the last thing in the footer.
2. Section headers should be in an `<h3>` element.
3. The map has [FontAwesome](http://fortawesome.github.io/Font-Awesome/) built in and can be included anywhere (e.g., `<i class='fa fa-th-list'></i>`).
4. Start and end `<table>` elements in the header / footer instead of in individual _format_ objects.

> The template supports queries that return **multiple results** for a single neighborhood. **HOWEVER:** They will still be wrapped by a single header / footer instead of repeating for each result.

## Inserting ||data||
The final piece of the template is taking the data returned by the query and wrapped by the header / footer and structuring it for display as a content block.

See this example from the neighborhood organization section:

```js
{
	"query" : "SELECT organizations.* FROM neighborhoods INNER JOIN organization_lookup ON neighborhoods.id = neighborhood INNER JOIN organizations ON organizations.id = organization",
	"header" : "<div class='service'><h3><i class='fa fa-tree'></i> Organization</h3></div>",
	"style" : [
		{
			"data" : "name",
			"format" : "<h4>||data||</h4>"
		},
		{
			"data" : "contact",
			"format" : "<h5>Contact person:</h5><p>||data||</p>"
		},
		{
			"data" : "email",
			"format" : "<h5>Email:</h5><p><a href='mailto:||data||'>||data||</a></p>"
		},
		{
			"data" : "phone",
			"format" : "<h5>Phone:</h5><p>||data||</p>"
		},
		{
			"data" : "url",
			"format" : "<p><a href='http://||data||' target='_blank'>Website</a></p>"
		}
	],
	"footer" : "</div>"
}
```

1. When creating the content block, the query will replace the data returned by the query whenever it sees **||data||**.
2. There can be multiple **||data||** strings in a single format to display the value multiple times (see the `mailto:` link).
3. _NULL_ values returned by the query will **hide the entire format block**.
4. Be sure to use single quotes (**'**) to define class names and link locations.
5. Use `target='_blank'` in all links to make sure links open in new windows.
