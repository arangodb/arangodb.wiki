# Simple Queries

Simple queries can be used if the query condition is straight forward simple, i. e., a document reference, all documents, a query-by-example, or a simple geo query. In a simple query you can specify exactly one collection and one condition. The result can then be sorted and result can be split into pages.

<hr>

 <ol><li><a href="SimpleQueries#wiki-1SimpleQueriesQueries">Queries</a> <ol><li><a href="SimpleQueries#wiki-1SimpleQueryDocument">db.<var>collection</var>.document(<var>document-reference</var>)</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryAll">db.<var>collection</var>.all()</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryByExample">db.<var>collection</var>.byExample()</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCount"><var>query</var>.count()</a> </li></ol>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesGeoQueries">Geo Queries</a> <ol><li><a href="SimpleQueries#wiki-1SimpleQueryNear">db.<var>collection</var>.near()</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryWithin">db.<var>collection</var>.within()</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryGeo">db.<var>collection</var>.geo()</a> </li></ol>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesEdgesQueries">Edges Queries</a> <ol><li><a href="SimpleQueries#wiki-1SimpleQueryEdges">edges.<var>collection</var>.edges()</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryInEdges">edges.<var>collection</var>.inEdges()</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryOutEdges">edges.<var>collection</var>.outEdges()</a> </li></ol>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesPagination">Pagination</a> <ol><li><a href="SimpleQueries#wiki-1SimpleQueryLimit"><var>query</var>.limit(<var>limit</var>)</a> </li><li><a href="SimpleQueries#wiki-1SimpleQuerySkip"><var>query</var>.skip(<var>skip</var>)</a> </li></ol>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesSequentialAccess">Sequential Access</a> <ol><li><a href="SimpleQueries#wiki-1SimpleQueryHasNext"><var>query</var>.hasNext()</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryNext"><var>query</var>.next()</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryNextRef"><var>query</var>.nextRef()</a> </li></ol>
</li></ol>



 <hr>



<a name="1SimpleQueriesQueries"></a>

## Queries

<a name="1SimpleQueryDocument"></a>
<b>document(<em>document-identifier</em>)</b>

The <tt>document</tt> operator finds a document given it's identifier. It returns the document. Undefined is returned if the document identifier is not valid.

Note that the returned docuement contains two pseudo-attributes, namely <tt>_id</tt> and <tt>_rev</tt>. The attribute <tt>_id</tt> contains the document reference and <tt>_rev</tt> contains the document revision.

<b>Examples</b>



    avocado> id = db.examples.save({ Hallo : "World" });
    "148759:5437094"
    
    avocado> doc = db.examples.document(id);
    { "Hallo" : "World", "_id" : "148759:5437094", "_rev" : 5437095 }
 


 <hr>



<a name="1SimpleQueryAll"></a>
<b>all()</b>

Selects all documents of a collection. You can use <tt>toArray</tt>, <tt>next</tt>, <tt>nextRef</tt>, or <tt>hasNext</tt> to access the result. The result can be limited using the <tt>skip</tt> and <tt>limit</tt> operator.

<b>Examples</b>



Use <tt>toArray</tt> to get all documents at once:

    avocado> db.five.all().toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 },
      { _id : 159896:1863832, _rev : 1863832, doc : 4 },
      { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]


Use <tt>next</tt> to loop over all documents:

    avocado> var a = db.five.all();
    avocado> while (a.hasNext()) print(a.next());
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
    { _id : 159896:1732760, _rev : 1732760, doc : 2 }
    { _id : 159896:1863832, _rev : 1863832, doc : 4 }
    { _id : 159896:1667224, _rev : 1667224, doc : 1 }
    { _id : 159896:1929368, _rev : 1929368, doc : 5 }
 


 <hr>



<a name="1SimpleQueryByExample"></a>
<b>byExample(<em>example</em>)</b>

Selects all documents of a collection that match the specified <em>example</em>. The example must be specified as an object, with the object attributes being the search values. Allowed attribute types for searching are numbers, strings, and boolean values.

You can use <tt>toArray</tt>, <tt>next</tt>, <tt>nextRef</tt>, or <tt>hasNext</tt> to access the result. The result can be limited using the <tt>skip</tt> and <tt>limit</tt> operator.

<b>Examples</b>



Use <tt>toArray</tt> to get all documents at once:

    avocado> db.users.all().toArray();
    [ { "_id" : "553063885:554702285", "_rev" : 554702285, "id" : 323, "name" : "Peter" }, 
      { "_id" : "553063885:554636749", "_rev" : 554636749, "id" : 535, "name" : "Peter" }, 
      { "_id" : "553063885:554833357", "_rev" : 554833357, "id" : 25, "name" : "Vladimir" } ]
    
    avocado> db.users.byExample({ "id" : 323 }).toArray();
    [ { "id" : 323, "name" : "Peter", "_id" : "553063885:554702285" } ]
    
    avocado> db.users.byExample({ "name" : "Peter" }).toArray();
    [ { "id" : 323, "name" : "Peter", "_id" : "553063885:554702285" }, 
      { "id" : 535, "name" : "Peter", "_id" : "553063885:554636749" } ]
    
    avocado> db.users.byExample({ "name" : "Peter", "id" : 535 }).toArray();
    [ { "id" : 535, "name" : "Peter", "_id" : "553063885:554636749" } ]


Use <tt>next</tt> to loop over all documents:

    avocado> var a = db.users.select( {"name" : "Peter" } );
    avocado> while (a.hasNext()) print(a.next());
    { "id" : 323, "name" : "Peter", "_id" : "553063885:554702285" } 
    { "id" : 535, "name" : "Peter", "_id" : "553063885:554636749" }
 


 <hr>



<a name="1SimpleQueryCount"></a>
<b>count()</b>

The <tt>count</tt> operator counts the number of document in the result set and returns that number. The <tt>count</tt> operator ignores any limits and returns the total number of documents found.

<b>count(<tt>true</tt>)</b>

If the result set was limited by the <tt>limit</tt> operator or documents were skiped using the <tt>skip</tt> operator, the <tt>count</tt> operator with argument <tt>true</tt> will use the number of elements in the final result set - after applying <tt>limit</tt> and <tt>skip</tt>.

<b>Examples</b>



Ignore any limit:

    avocado> db.five.all().limit(2).count();
    5


Counting any limit or skip:

    avocado> db.five.all().limit(2).count(true);
    2
 




<a name="1SimpleQueriesGeoQueries"></a>

## Geo Queries

The AvocadoDB allows to selects documents based on geographic coordinates. In order for this to work, a geo-spatial index must be defined. This index will use a very elaborate algorithm to lookup neighbours that is a magnitude faster than a simple R* index.

In general a geo coordinate is a pair of latitude and longitude. This can either be an list with two elements like <tt>[ -10, +30 ]</tt> (latitude first, followed by longitude) or an object like <tt>{ lon: -10, lat: +30 }</tt>. In order to find all documents within a given radius around a coordinate use the <tt>within</tt> operator. In order to find all documents near a given document use the <tt>near</tt> operator.

It is possible to define more than one geo-spatial index per collection. In this case you must give a hint using the <tt>geo</tt> operator which of indexes should be used in a query.

<hr>



<a name="1SimpleQueryNear"></a>
<b>near(<em>latitiude</em>, <em>longitude</em>)</b>

The default will find at most 100 documents near the coordinate (<em>latitiude</em>, <em>longitude</em>). The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached. It is possible to change the limit using the <em>limit</em> operator.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<b>near(<em>latitiude</em>, <em>longitude</em>).limit(<em>limit</em>)</b>

Limits the result to <em>limit</em> documents. Note that <em>limit</em> can be more than 100, this will raise the default limit.

<b>near(<em>latitiude</em>, <em>longitude</em>).distance()</b>

This will add an attribute <tt>distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<b>near(<em>latitiude</em>, <em>longitude</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

<b>Examples</b>



To get the nearst two locations:

    avocado> db.geo.ensureGeoIndex("loc");
    162534834
    
    avocado> for (i = -90;  i <= 90;  i += 10) {
    .......>   for (j = -180; j <= 180; j += 10) {
    .......>     db.geo.save({ name : "Name/" + i + "/" + j,
    .......>                   loc: [ i, j ] }); } }
    
    avocado> db.geo.count();
    703
    
    avocado> db.geo.near(0,0).limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:22348544, _rev : 22348544, name : Name/-10/0, loc : [ -10, 0 ] } ]


If you need the distance as well, then you can use:

    avocado> db.geo.near(0,0).distance().limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] } ]


<b>near(<em>latitude</em>, <em>longitude</em>)</b>

The default will find at most 100 documents near the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached. It is possible to change the limit using the <em>limit</em> operator.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<b>near(<em>latitude</em>, <em>longitude</em>).limit(<em>limit</em>)</b>

Limits the result to <em>limit</em> documents. Note that <em>limit</em> can be more than 100, this will raise the default limit.

<b>near(<em>latitude</em>, <em>longitude</em>).distance()</b>

This will add an attribute <tt>distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<b>near(<em>latitude</em>, <em>longitude</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

<b>Examples</b>



To get the nearst two locations:

    avocado> db.geo.ensureGeoIndex("loc");
    162534834
    
    avocado> for (i = -90;  i <= 90;  i += 10) {
    .......>   for (j = -180; j <= 180; j += 10) {
    .......>     db.geo.save({ name : "Name/" + i + "/" + j,
    .......>                   loc: [ i, j ] }); } }
    
    avocado> db.geo.count();
    703
    
    avocado> db.geo.near(0,0).limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:22348544, _rev : 22348544, name : Name/-10/0, loc : [ -10, 0 ] } ]


If you need the distance as well, then you can use:

    avocado> db.geo.near(0,0).distance().limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] } ]
 


 <hr>



<a name="1SimpleQueryWithin"></a>
<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>)</b>

This will find all documents with in a given radius around the coordinate (<em>latitiude</em>, <em>longitude</em>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>).distance()</b>

This will add an attribute <tt>_distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

<b>Examples</b>



To find all documents within a radius of 2000 km use:

    avocado> db.geo.within(0, 0, 2000 * 1000).distance().toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:24707840, _rev : 24707840, distance : 1111949.3, name : Name/0/-10, loc : [ 0, -10 ] },
      { _id : 131840:24838912, _rev : 24838912, distance : 1111949.3, name : Name/0/10, loc : [ 0, 10 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] },
      { _id : 131840:27198208, _rev : 27198208, distance : 1111949.3, name : Name/10/0, loc : [ 10, 0 ] },
      { _id : 131840:22414080, _rev : 22414080, distance : 1568520.6, name : Name/-10/10, loc : [ -10, 10 ] },
      { _id : 131840:27263744, _rev : 27263744, distance : 1568520.6, name : Name/10/10, loc : [ 10, 10 ] },
      { _id : 131840:22283008, _rev : 22283008, distance : 1568520.6, name : Name/-10/-10, loc : [ -10, -10 ] },
      { _id : 131840:27132672, _rev : 27132672, distance : 1568520.6, name : Name/10/-10, loc : [ 10, -10 ] } ]


<b>within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>)</b>

This will find all documents with in a given radius around the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<b>within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>).distance()</b>

This will add an attribute <tt>_distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<b>within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

<b>Examples</b>



To find all documents within a radius of 2000 km use:

    avocado> db.geo.within(0, 0, 2000 * 1000).distance().toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:24707840, _rev : 24707840, distance : 1111949.3, name : Name/0/-10, loc : [ 0, -10 ] },
      { _id : 131840:24838912, _rev : 24838912, distance : 1111949.3, name : Name/0/10, loc : [ 0, 10 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] },
      { _id : 131840:27198208, _rev : 27198208, distance : 1111949.3, name : Name/10/0, loc : [ 10, 0 ] },
      { _id : 131840:22414080, _rev : 22414080, distance : 1568520.6, name : Name/-10/10, loc : [ -10, 10 ] },
      { _id : 131840:27263744, _rev : 27263744, distance : 1568520.6, name : Name/10/10, loc : [ 10, 10 ] },
      { _id : 131840:22283008, _rev : 22283008, distance : 1568520.6, name : Name/-10/-10, loc : [ -10, -10 ] },
      { _id : 131840:27132672, _rev : 27132672, distance : 1568520.6, name : Name/10/-10, loc : [ 10, -10 ] } ]
 


 <hr>



<a name="1SimpleQueryGeo"></a>
<b>geo(<em>location</em>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b>geo(<em>location</em>, <tt>true</tt>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b>geo(<em>latitiude</em>, <em>longitude</em>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b>Examples</b>



Assume you have a location stored as list in the attribute <tt>home</tt> and a destination stored in the attribute <tt>work</tt>. Than you can use the <tt>geo</tt> operator to select, which coordinates to use in a near query.

    avocado> for (i = -90;  i <= 90;  i += 10)
    .......>   for (j = -180;  j <= 180;  j += 10) 
    .......>     db.complex.save({ name : "Name/" + i + "/" + j, 
    .......>                       home : [ i, j ], 
    .......>                       work : [ -i, -j ] });
    
    avocado> db.complex.near(0, 170).limit(5);
    exception in file \'/simple-query\' at 1018,5: an geo-index must be known
    
    avocado> db.complex.ensureGeoIndex("home");
    avocado> db.complex.near(0, 170).limit(5).toArray();
    [ { _id : 48834092:74655276, _rev : 74655276, name : Name/0/170, home : [ 0, 170 ], work : [ 0, -170 ] },
      { _id : 48834092:74720812, _rev : 74720812, name : Name/0/180, home : [ 0, 180 ], work : [ 0, -180 ] }, 
      { _id : 48834092:77080108, _rev : 77080108, name : Name/10/170, home : [ 10, 170 ], work : [ -10, -170 ] },
      { _id : 48834092:72230444, _rev : 72230444, name : Name/-10/170, home : [ -10, 170 ], work : [ 10, -170 ] },
      { _id : 48834092:72361516, _rev : 72361516, name : Name/0/-180, home : [ 0, -180 ], work : [ 0, 180 ] } ]      
    
    avocado> db.complex.geo("work").near(0, 170).limit(5);
    exception in file \'/simple-query\' at 1018,5: an geo-index must be known
    
    avocado> db.complex.ensureGeoIndex("work");
    avocado> db.complex.geo("work").near(0, 170).limit(5).toArray();
    [ { _id : 48834092:72427052, _rev : 72427052, name : Name/0/-170, home : [ 0, -170 ], work : [ 0, 170 ] }, 
      { _id : 48834092:72361516, _rev : 72361516, name : Name/0/-180, home : [ 0, -180 ], work : [ 0, 180 ] }, 
      { _id : 48834092:70002220, _rev : 70002220, name : Name/-10/-170, home : [ -10, -170 ], work : [ 10, 170 ] }, 
      { _id : 48834092:74851884, _rev : 74851884, name : Name/10/-170, home : [ 10, -170 ], work : [ -10, 170 ] }, 
      { _id : 48834092:74720812, _rev : 74720812, name : Name/0/180, home : [ 0, 180 ], work : [ 0, -180 ] } ]


<b>geo(<em>location</em>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b>geo(<em>location</em>, <tt>true</tt>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b>geo(<em>latitude</em>, <em>longitude</em>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b>Examples</b>



Assume you have a location stored as list in the attribute <tt>home</tt> and a destination stored in the attribute <tt>work</tt>. Than you can use the <tt>geo</tt> operator to select, which coordinates to use in a near query.

    avocado> for (i = -90;  i <= 90;  i += 10)
    .......>   for (j = -180;  j <= 180;  j += 10) 
    .......>     db.complex.save({ name : "Name/" + i + "/" + j, 
    .......>                       home : [ i, j ], 
    .......>                       work : [ -i, -j ] });
    
    avocado> db.complex.near(0, 170).limit(5);
    exception in file \'/simple-query\' at 1018,5: an geo-index must be known
    
    avocado> db.complex.ensureGeoIndex("home");
    avocado> db.complex.near(0, 170).limit(5).toArray();
    [ { _id : 48834092:74655276, _rev : 74655276, name : Name/0/170, home : [ 0, 170 ], work : [ 0, -170 ] },
      { _id : 48834092:74720812, _rev : 74720812, name : Name/0/180, home : [ 0, 180 ], work : [ 0, -180 ] }, 
      { _id : 48834092:77080108, _rev : 77080108, name : Name/10/170, home : [ 10, 170 ], work : [ -10, -170 ] },
      { _id : 48834092:72230444, _rev : 72230444, name : Name/-10/170, home : [ -10, 170 ], work : [ 10, -170 ] },
      { _id : 48834092:72361516, _rev : 72361516, name : Name/0/-180, home : [ 0, -180 ], work : [ 0, 180 ] } ]      
    
    avocado> db.complex.geo("work").near(0, 170).limit(5);
    exception in file \'/simple-query\' at 1018,5: an geo-index must be known
    
    avocado> db.complex.ensureGeoIndex("work");
    avocado> db.complex.geo("work").near(0, 170).limit(5).toArray();
    [ { _id : 48834092:72427052, _rev : 72427052, name : Name/0/-170, home : [ 0, -170 ], work : [ 0, 170 ] }, 
      { _id : 48834092:72361516, _rev : 72361516, name : Name/0/-180, home : [ 0, -180 ], work : [ 0, 180 ] }, 
      { _id : 48834092:70002220, _rev : 70002220, name : Name/-10/-170, home : [ -10, -170 ], work : [ 10, 170 ] }, 
      { _id : 48834092:74851884, _rev : 74851884, name : Name/10/-170, home : [ 10, -170 ], work : [ -10, 170 ] }, 
      { _id : 48834092:74720812, _rev : 74720812, name : Name/0/180, home : [ 0, 180 ], work : [ 0, -180 ] } ]
 




<a name="1SimpleQueriesEdgesQueries"></a>

## Edges Queries

<a name="1SimpleQueryEdges"></a>
<b>edges(<em>vertices</em>)</b>

The <tt>edges</tt> operator finds all edges starting from (outbound) or ending in (inbound) a document from <em>vertices</em>.

<b>Examples</b>



    avocado> edges.edges-collection.edges("195189:1702517");
    [ { _id : 2030197:3537525, _rev : 3537525, _from : 195189:1702517, _to : 195189:1833589, label : knows } ]
 


 <hr>



<a name="1SimpleQueryInEdges"></a>
<b>inEdges(<em>vertices</em>)</b>

The <tt>edges</tt> operator finds all edges ending in (inbound) a document from <em>vertices</em>.

<b>Examples</b>



    avocado> edges.edges-collection.edges("195189:1702517");
    [ { _id : 2030197:3537525, _rev : 3537525, _from : 195189:1702517, _to : 195189:1833589, label : knows } ]
 


 <hr>



<a name="1SimpleQueryOutEdges"></a>
<b>outEdges(<em>vertices</em>)</b>

The <tt>edges</tt> operator finds all edges starting from (outbound) a document from <em>vertices</em>.

<b>Examples</b>



    avocado> edges.edges-collection.inEdges("195189:1702517");
    [ { _id : 2030197:3537525, _rev : 3537525, _from : 195189:1702517, _to : 195189:1833589, label : knows } ]
 




<a name="1SimpleQueriesPagination"></a>

## Pagination

If, for example, you display the result of a user search, then you are in general not interested in the completed result set, but only the first 10 or so documents. Or maybe the next 10 documents for the second page. In this case, you can the <tt>skip</tt> and <tt>limit</tt> operators. These operators works like LIMIT in MySQL.

<tt>skip</tt> used together with <tt>limit</tt> can be used to implement pagination. The <tt>skip</tt> operator skips over the first n documents. So, in order to create result pages with 10 result documents per page, you can use <tt>skip(n * 10).limit(10)</tt> to access the 10 documents on the n.th page. This result should be sorted, so that the pagination works in a predicable way.

<a name="1SimpleQueryLimit"></a>
<b>limit(<em>number</em>)</b>

Limits a result to the first <em>number</em> documents. Specifying a limit of <tt>0</tt> returns no documents at all. If you do not need a limit, just do not add the limit operator. If you specifiy a negtive limit of <tt>-n</tt>, this will return the last <tt>n</tt> documents instead.

In general the input to <tt>limit</tt> should be sorted. Otherwise it will be unclear which documents are used in the result set.

<b>Examples</b>



    avocado> db.five.all().toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 },
      { _id : 159896:1863832, _rev : 1863832, doc : 4 },
      { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]
    
    avocado> db.five.all().limit(2).toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 } ]
    
    avocado> db.five.all().limit(-2);
    [ { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]
 


 <hr>



<a name="1SimpleQuerySkip"></a>
<b>skip(<em>number</em>)</b>

Skips the first <em>number</em> documents.

In general the input to <tt>limit</tt> should be sorted. Otherwise it will be unclear which documents are used in the result set.

<b>Examples</b>



    avocado> db.five.all().toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 },
      { _id : 159896:1863832, _rev : 1863832, doc : 4 },
      { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]
    
    avocado> db.five.all().skip(3).toArray();
    [ { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]
 




<a name="1SimpleQueriesSequentialAccess"></a>

## Sequential Access

<a name="1SimpleQueryHasNext"></a>
<b>hasNext()</b>

The <tt>hasNext</tt> operator returns <tt>true</tt>, then the cursor still has documents. In this case the next document can be accessed using the <tt>next</tt> operator, which will advance the cursor.

    avocado> var a = db.five.all();
    avocado> while (a.hasNext()) print(a.next());
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
    { _id : 159896:1732760, _rev : 1732760, doc : 2 }
    { _id : 159896:1863832, _rev : 1863832, doc : 4 }
    { _id : 159896:1667224, _rev : 1667224, doc : 1 }
    { _id : 159896:1929368, _rev : 1929368, doc : 5 }
 


 <hr>



<a name="1SimpleQueryNext"></a>
<b>next()</b>

If the <tt>hasNext</tt> operator returns <tt>true</tt>, then the underlying cursor of the simple query still has documents. In this case the next document can be accessed using the <tt>next</tt> operator, which will advance the underlying cursor. If you use <tt>next</tt> on an exhausted cursor, then <tt>undefined</tt> is returned.

    avocado> db.five.all().next();
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
 


 <hr>



<a name="1SimpleQueryNextRef"></a>
<b>nextRef()</b>

If the <tt>hasNext</tt> operator returns <tt>true</tt>, then the underlying cursor of the simple query still has documents. In this case the next document reference can be accessed using the <tt>nextRef</tt> operator, which will advance the cursor. If you use <tt>next</tt> on an exhausted cursor, then <tt>undefined</tt> is returned.

    avocado> db.five.all().nextRef();
    159896:1798296
 


 


