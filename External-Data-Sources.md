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

## Recipes and Food Pairing projects

### [Yummly](https://www.yummly.com/)

They have an data service that's a bit pricey, but you can also find scraped datasets from people who probably subscribed to the academic version and then scraped as many recipes as they could using the account -- (for instance here)[http://isia.ict.ac.cn/dataset/home.html]

### [Flavor Network](https://github.com/lingcheng99/Flavor-Network)

This is an example of some of the chemical compound based flavor analysis that we could do for ranking food similarity based on the flavor space rather than just the tag or visual appearance space. When I tried to track down the source of the data by looking at the original study it led me to a few different sources -- FooDB listed above was one of them. 

### [Recipe Analysis](https://github.com/conwayyao/Recipe-Analysis)

Just another github project with some analysis of more yummly data.  

## Food Image Datasets/Studies

### [Food 101](http://www.vision.ee.ethz.ch/datasets_extra/food-101/)

100k labeled food images -- 100 labels (apple pie, baby back ribs, baklava...) with 1000 images each.

### [IM2Recipe / Recipe1M](http://im2recipe.csail.mit.edu/)

This study actually covers a lot of what I had in mind. They've built a food embedding space by minimizing the loss from multiple input models. Using ingredients and recipes as a proxy for the way the food tastes (but also to the nutrients they contain), this essentially allows us to build a model that maps food images onto something that is hopefully representative of a taste space (but also the nutrient space). Such an embedding would provide the ideal space for building our crystal bowl decision tree.

## More Generic Data sources

These sources all have bigger scopes than just food, but food is a subset for each of them.

### [ITIS](https://www.itis.gov/)

Integrated Taxonomic Information System

### [Wikipedia](https://en.wikipedia.org/)

Like, duh... It isn't structured data, but there are a number of semi-structured lists such as [list of cuisines](https://en.wikipedia.org/wiki/List_of_cuisines) or [list of mexican dishes](https://en.wikipedia.org/wiki/List_of_Mexican_dishes). The only problem is that some of the lists are in tables and others are just bulleted lists, so it would take a bit of work to extract a list of dish names which could be very helpful for our purposes. 

Wikipedia also offers full snapshot downloads for offline processing. 

### [DBpedia](https://wiki.dbpedia.org/)

This is mostly based on the wikipedia data set, however it's already been processed into a more structured format. The format is an "ontology" though, which is itself not entirely straight forward to using. 

## Tooling and Data Formats

It would be an interesting problem in and of itself just trying to unify some of these data sources. It might also be kind of a fruitless effort though, as it seems like some of these data sources were themselves attempts to unify or even just simplify other data sources. The formats used are all over the place:

* csv
* specific database exports (access, mysql, sqlite...)
* xml
* owl (xml), rdf (ttl)
* mediawiki

I personally think that a knowledge graph is the right way to go for dealing with the data. That's exactly what the [semantic web](https://en.wikipedia.org/wiki/Semantic_Web) style ontology formats offer (dbpedia and foodon for instance). However, I can relate to [one bloggers comment that RDF has the aesthetics of _steampunk_](https://cran.r-project.org/web/packages/rdflib/vignettes/rdf_intro.html). It's hard to say if [SPARQL](https://en.wikipedia.org/wiki/SPARQL) would suffice for our purposes, or if we'd need to use [Prolog](https://en.wikipedia.org/wiki/Prolog) for deriving various inferences. I recently came across [Grakn/Grakl](http://grakn.ai/) which could offer a lighter weighted more modern feeling tool set, but I'm also a bit weary that mass adoption of grakn could create yet another tower of babel in the world of ontologies given what seems to be a very haphazard approach to schema namespacing.


