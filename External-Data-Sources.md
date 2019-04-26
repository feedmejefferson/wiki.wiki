## Images

Originally we limited ourselves to public domain images so we didn't have to worry about handling attributions and new they were safe for commercial use and any modifications would be allowed if we chose, but we later expanded our search to include creative commons BY (attribution required) as long as it didn't include NC (no commercial use) restrictions. Now all of our pages (except for the data explorers) include attribution details and links.

* [Pexels](https://www.pexels.com/search/food/)
* [Flickr](https://www.flickr.com/search/?text=food&license=4%2C5%2C6%2C9%2C10)

## Food Data

There are a ton of external data sources that include lots of rich food data. Some are limited to food, but some are much broader, but still include a rich set of food data (e.g. wikipedia). 

### [USDA](https://ndb.nal.usda.gov/ndb/)

It's _'merican_!

### [FooDB](http://foodb.ca/)

Canadian, but not exactly the USDA's Canadian couterpart -- something else I think. I haven't looked too closely, but I saw that they use both ITIS ids and wikipedia pages as a sort of global id to help link to other food sources and I couldn't help noticing that _peanut_ links to the wikipedia page for the brand name `Mr. Peanut` rather than the main peanut page. I'm sure this is an oversite, but it illustrates how messy all of this data can be.

### [LanguaL](http://www.langual.org/)

This is a Danish consulting company that has apparently been compiling food taxonomies used by governmental agencies. The USDA legacy dataset references a lot of their food ids as does the European counterpart. The 2017 taxonomy seems to have doubled in size since the previous release in 2014 and it looks like it was because they added in all of the EFSA (European Food Safety Agency) FoodEx2 labels. 

### [FoodOn](https://foodon.org/)

Basically it looks like they took LanguaL and converted it over to an OWL/RDF format. I haven't looked closely enough to see if they're using the older LanguaL taxonomies, or if they've included the FoodEx2 taxonomies as well. 

## More Generic Data sources

These sources all have bigger scopes than just food, but food is a subset for each of them.

### [ITIS](https://www.itis.gov/)

Integrated Taxonomic Information System

### [Wikipedia](https://en.wikipedia.org/)

Like, duh... It isn't structured data, but there are a number of semi-structured lists such as [list of cuisines](https://en.wikipedia.org/wiki/List_of_cuisines) or [list of mexican dishes](https://en.wikipedia.org/wiki/List_of_Mexican_dishes). The only problem is that some of the lists are in tables and others are just bulleted lists, so it would take a bit of work to extract a list of dish names which could be very helpful for our purposes. 

Wikipedia also offers full snapshot downloads for offline processing. 

### [DBpedia](https://wiki.dbpedia.org/)

This is mostly based on the wikipedia data set, however it's already been processed into a more structured format. The format is an "ontology" though, which is itself not entirely straight forward to using. 