# Skip-Lists

This is an introduction to ArangoDB's skip-lists.

<hr>

<ul><li><a href="IndexSkiplist">Skip-Lists</a> <ul><li><a href="IndexSkiplist#wiki-1IndexSkiplistIntro">Skiplist Indexes</a>  </li><li><a href="IndexSkiplist#wiki-1IndexSkiplistShell">Accessing Skip-List Indexes from the Shell</a> <ul><li><a href="IndexSkiplist#wiki-1IndexSkiplistShellEnsureUniqueSkiplist">collection.ensureUniqueSkiplist</a> </li><li><a href="IndexSkiplist#wiki-1IndexSkiplistShellEnsureSkiplist">collection.ensureSkiplist</a> </li></ul>
</li></ul>
</li></ul>



<hr>

 

<a name="1IndexSkiplistIntro"></a>

## Skiplist Indexes

It is possible to define a skip-list index on one or more attributes (or paths) of a documents. This skip-list is then used in queries to locate documents within a given range. If the skip-list is unique, then no two documents are allowed to have the same set of attribute values.

<a name="1IndexSkiplistShell"></a>

## Accessing Skip-List Indexes from the Shell

<a name="1IndexSkiplistShellEnsureUniqueSkiplist"></a>
 <hr>

<tt>&lt;b>ensureUniqueSkiplist(<em>field1</em>, <em>field2</em>, ..., <em>fieldn</em>)</b></tt><hr>

 Creates a skiplist index on all documents using attributes as paths to the fields. At least one attribute must be given. All documents, which do not have the attribute path or with ore or more values that are not suitable, are ignored.

In case that the index was successfully created, the index identifier is returned.

    arango> db.geo2.drop();
    true
    
    arango> db.geo2.ensureGeoIndex("location.latitude", "location.longitude");
    23735273
    
    arango> for (i = -90;  i <= 90;  i += 10) 
    .......>   for (j = -180; j <= 180; j += 10)
    .......>     db.geo2.save({ name : "Name" + i + "-" + j,
    .......>                    location: { latitude : i,
    .......>                                longitude : j } });
    
    arango> db.geo2.near(0,0);
    { "location" : { "latitude" : 0, "longitude" : 0 },
      "name" : "Name0-0", 
      "_id" : "48956356:73466820" }
    { "location" : { "latitude" : 0, "longitude" : -10 },
      "name" : "Name0--10",
      "_id" : "48956356:73401284" }
    .
    .
    { "location" : { "latitude" : 20, "longitude" : -10 },
      "name" : "Name20--10",
      "_id" : "48956356:75891652" }
    { "location" : { "latitude" : 10, "longitude" : 20 },
      "name" : "Name10-20",
      "_id" : "48956356:74843076" }
    ...more results...
 




<a name="1IndexSkiplistShellEnsureSkiplist"></a>
 <hr>

<tt>&lt;b>ensureSkiplist(<em>field1</em>, <em>field2</em>, ..., <em>fieldn</em>)</b></tt><hr>

 Creates a multi skiplist index on all documents using attributes as paths to the fields. At least one attribute must be given. All documents, which do not have the attribute path or with ore or more values that are not suitable, are ignored.

In case that the index was successfully created, the index identifier is returned.

    arango> db.geo2.drop();
    true
    
    arango> db.geo2.ensureGeoIndex("location.latitude", "location.longitude");
    23735273
    
    arango> for (i = -90;  i <= 90;  i += 10) 
    .......>   for (j = -180; j <= 180; j += 10)
    .......>     db.geo2.save({ name : "Name" + i + "-" + j,
    .......>                    location: { latitude : i,
    .......>                                longitude : j } });
    
    arango> db.geo2.near(0,0);
    { "location" : { "latitude" : 0, "longitude" : 0 },
      "name" : "Name0-0", 
      "_id" : "48956356:73466820" }
    { "location" : { "latitude" : 0, "longitude" : -10 },
      "name" : "Name0--10",
      "_id" : "48956356:73401284" }
    .
    .
    { "location" : { "latitude" : 20, "longitude" : -10 },
      "name" : "Name20--10",
      "_id" : "48956356:75891652" }
    { "location" : { "latitude" : 10, "longitude" : 20 },
      "name" : "Name10-20",
      "_id" : "48956356:74843076" }
    ...more results...
 


 


