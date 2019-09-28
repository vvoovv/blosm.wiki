To get OpenStreetMap data limited by city boundaries one needs to perform the following steps:
* get an OpenStreetMap _id_ for the city boundaries
* paste a text request to the OpenStreetMap server with the boundaries _id_ to the dedicated field
* execute the resulting request

Each of the above steps is explained below

### Get an OpenStreetMap _id_ for the city boundaries
Type the name of the city in the search field at https://www.openstreetmap.org and press the _GO_ button.

Click on a search result to see it on the map. Important: the search result should be represented as city boundaries rather than a point. If you see a point instead of the city boundaries, click the browser button "Back" and try the other searhc results.

You should see the line _Relation: \<City name or description\> (\<id\>)_, for example _Relation: Montreal (8508277)_. The _id_ will be needed in the next step.

You may want to click the browser button "Back" and try the other search results to find the best fit for you.

### Paste a text request to the OpenStreetMap server with the boundaries _id_ to the dedicated field
Open the page http://overpass-turbo.eu

Paste the text request to the field on the left side:
```
[out:xml];
(
  node(area:3600000000);
  <;
);
out;
```
Replace the number _3600000000_ for the sum of _3600000000_ and the boundaries _id_. For example, if the boundaries _id_ is 8508277, then the sum would be 3608508277 and the resulting request would be
```
[out:xml];
(
  node(area:3608508277);
  <;
);
out;
```

### Execute the resulting request
Press _Export -> Data -> raw data directly from Overpass API -> done_

Save the file with the extension _.osm_.

Now you can import the file to Blender with the help of _blender-osm_ addon