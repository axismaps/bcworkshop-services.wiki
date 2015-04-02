The sidebar in both the services and process map is controlled by a template system that allows you to change and add new data to the sidebar. The template system has 3 main functions:
1. Define the query that selects the data
2. Set the styling around the data to be displayed
3. Insert the values returned by the query into the template

The template is stored in **js/template/js** and looks something like this:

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

## Query basics

## Header / footer

## ||data||