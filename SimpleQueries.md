# Simple Queries

Simple queries can be used if the query condition is straight forward, i. e., a document reference, all documents, a query-by-example, or a simple geo query. In a simple query you can specify exactly one collection and one query criteria. In the following sections we describe the JavaScript shell interface for simple queries, which you can use within the ArangoDB shell and within actions and transactions. For other languages see the corresponding language API documentation.

If a query returns a cursor, then you can use <tt>hasNext</tt> and <tt>next</tt> to iterate over the result set or <tt>toArray</tt> to convert it to an array.

<hr>

<ul><li><a href="SimpleQueries">Simple Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueriesQueries">Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryDocument">collection.document</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryAll">collection.all</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryByExample">collection.byExample</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryFirstExample">collection.firstExample</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCollectionCount">collection.count</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryToArray">collection.toArray</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesGeoQueries">Geo Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryNear">collection.near</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryWithin">collection.within</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryGeo">collection.geo</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesEdgesQueries">Edges Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryEdges">edges-collection.edges</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryInEdges">edges-collection.inEdges</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryOutEdges">edges-collection.outEdges</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesPagination">Pagination</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryLimit">query.limit</a> </li><li><a href="SimpleQueries#wiki-1SimpleQuerySkip">query.skip</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesCursor">Sequential Access and Cursors</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryHasNext">query.hasNext</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryNext">query.next</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryDispose">query.dispose</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCount">query.count</a> </li></ul>
</li></ul>
</li></ul>



<hr>

 

<a name="1SimpleQueriesQueries"></a>

## Queries

<a name="1SimpleQueryDocument"></a>
 <hr>

<tt>&lt;b><em>collection</em>.document(<em>document</em>)</b></tt><hr>

 The <tt>document</tt> method finds a document given it's identifier. It returns the document. Note that the returned document contains two pseudo-attributes, namely <tt>_id</tt> and <tt>_rev</tt>. <tt>_id</tt> contains the document-handle and <tt>_rev</tt> the revision of the document.

An error is thrown if there <tt>_rev</tt> does not longer match the current revision of the document.

An error is thrown if the document does not exists.

The document must be part of the <em>collection</em>; otherwise, an error is thrown.

<hr>

<tt>&lt;b><em>collection</em>.document(<em>document-handle</em>)</b></tt><hr>

 As before. Instead of document a <em>document-handle</em> can be passed as first argument.

<b>Examples</b>



Returns the document for a document-handle:

    arango> db.example.document("1432124/2873916");
    { "_id" : "1432124/2873916", "_rev" : 2873916, "Hallo" : "World" }
 

An error is raised if the document is unknown:

    arango> db.example.document("1432124/123456");
    JavaScript exception in file '(arango)' at 1,12:
      [ArangoError 1202: document not found: document not found]
    !db.example.document("1432124/123456");
    !           ^
 

An error is raised if the handle is invalid:

    arango> db.example.document("12345");
    JavaScript exception in file '(arango)' at 1,12:
      [ArangoError 10: bad parameter: <document-idenifier> must be a document identifier]
    !db.example.document("12345");
    !           ^
  




<a name="1SimpleQueryAll"></a>
 <hr>

<tt>&lt;b>all()</b></tt><hr>

 Selects all documents of a collection and returns a cursor. You can use <tt>toArray</tt>, <tt>next</tt>, or <tt>hasNext</tt> to access the result. The result can be limited using the <tt>skip</tt> and <tt>limit</tt> operator.

<b>Examples</b>



Use <tt>toArray</tt> to get all documents at once:

    arango> db.five.all().toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 },
      { _id : 159896:1863832, _rev : 1863832, doc : 4 },
      { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]


Use <tt>next</tt> to loop over all documents:

    arango> var a = db.five.all();
    arango> while (a.hasNext()) print(a.next());
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
    { _id : 159896:1732760, _rev : 1732760, doc : 2 }
    { _id : 159896:1863832, _rev : 1863832, doc : 4 }
    { _id : 159896:1667224, _rev : 1667224, doc : 1 }
    { _id : 159896:1929368, _rev : 1929368, doc : 5 }
 




<a name="1SimpleQueryByExample"></a>
 <hr>

<tt>&lt;b><em>collection</em>.byExample(<em>example</em>)</b></tt><hr>

 Selects all documents of a collection that match the specified example and returns a cursor.

You can use <tt>toArray</tt>, <tt>next</tt>, or <tt>hasNext</tt> to access the result. The result can be limited using the <tt>skip</tt> and <tt>limit</tt> operator.

An attribute name of the form <tt>a.b</tt> is interpreted as attribute path, not as attribute. If you use

<tt>{ a : { c : 1 }}</tt>

as example, then you will find all documents, such that the attribute <tt>a</tt> contains a document of the form <tt>{c : 1 }</tt>. E.g., the document

<tt>{ a : { c : 1 }, b : 1 }</tt>

will match, but the document

<tt>{ a : { c : 1, b : 1 }}</tt>

will not.

However, if you use

<tt>{ a.c : 1 }</tt>,

then you will find all documents, which contain a sub-document in <tt>a</tt> that has an attribute <tt>c</tt> of value <tt>1</tt>. E.g., both documents

<tt>{ a : { c : 1 }, b : 1 }</tt> and

<tt>{ a : { c : 1, b : 1 }}</tt>

will match.

<hr>

<tt>&lt;b><em>collection</em>.byExample(<em>path1</em>, <em>value1</em>, ...)</b></tt><hr>

 As alternative you can supply a list of paths and values.

<b>Examples</b>



Use <tt>toArray</tt> to get all documents at once:

    arango> db.users.all().toArray();
    [ { "_id" : "553063885:554702285", "_rev" : 554702285, "id" : 323, "name" : "Peter" }, 
      { "_id" : "553063885:554636749", "_rev" : 554636749, "id" : 535, "name" : "Peter" }, 
      { "_id" : "553063885:554833357", "_rev" : 554833357, "id" : 25, "name" : "Vladimir" } ]
    
    arango> db.users.byExample({ "id" : 323 }).toArray();
    [ { "id" : 323, "name" : "Peter", "_id" : "553063885:554702285" } ]
    
    arango> db.users.byExample({ "name" : "Peter" }).toArray();
    [ { "id" : 323, "name" : "Peter", "_id" : "553063885:554702285" }, 
      { "id" : 535, "name" : "Peter", "_id" : "553063885:554636749" } ]
    
    arango> db.users.byExample({ "name" : "Peter", "id" : 535 }).toArray();
    [ { "id" : 535, "name" : "Peter", "_id" : "553063885:554636749" } ]
 

Use <tt>next</tt> to loop over all documents:

    arango> var a = db.users.select( {"name" : "Peter" } );
    arango> while (a.hasNext()) print(a.next());
    { "id" : 323, "name" : "Peter", "_id" : "553063885:554702285" } 
    { "id" : 535, "name" : "Peter", "_id" : "553063885:554636749" }
  




<a name="1SimpleQueryFirstExample"></a>
 <hr>

<tt>&lt;b><em>collection</em>.firstExample(<em>example</em>)</b></tt><hr>

 Returns the a document of a collection that match the specified example or <tt>null</tt>. The example must be specified as paths and values. See <a href="group#wiki-#wiki-SimpleQuery#wiki-1gad5400b47defbb181e306315ba94bb918">JSF_ArangoCollection_prototype_byExample</a> for details.

<hr>

<tt>&lt;b><em>collection</em>.firstExample(<em>path1</em>, <em>value1</em>, ...)</b></tt><hr>

 As alternative you can supply a list of paths and values.

<b>Examples</b>



    arango> db.users.firstExample("name", 1237);
    { "_id" : "100225/83049373", "_rev" : 83049373, "name" : 1237 }
  




<a name="1SimpleQueryCollectionCount"></a>
 <hr>

<tt>&lt;b><em>collection</em>.count()</b></tt><hr>

 Returns the number of living documents in the collection.

<b>Examples</b>



    arango> db.users.count();
    10001
 




<a name="1SimpleQueryToArray"></a>
 <hr>

<tt>&lt;b><em>collection</em>.toArray()</b></tt><hr>

 Converts the collection into an array of documents. Never use this call in a production environment. 




<a name="1SimpleQueriesGeoQueries"></a>

## Geo Queries

The ArangoDB allows to selects documents based on geographic coordinates. In order for this to work, a geo-spatial index must be defined. This index will use a very elaborate algorithm to lookup neighbors that is a magnitude faster than a simple R* index.

In general a geo coordinate is a pair of latitude and longitude. This can either be an list with two elements like <tt>[-10, +30]</tt> (latitude first, followed by longitude) or an object like <tt>{lon: -10, lat: +30}</tt>. In order to find all documents within a given radius around a coordinate use the <tt>within</tt> operator. In order to find all documents near a given document use the <tt>near</tt> operator.

It is possible to define more than one geo-spatial index per collection. In this case you must give a hint using the <tt>geo</tt> operator which of indexes should be used in a query.

<a name="1SimpleQueryNear"></a>
 <hr>

<tt>&lt;b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>)</b></tt><hr>



The default will find at most 100 documents near the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached. It is possible to change the limit using the <em>limit</em> operator.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<tt>near</tt> does not support negative skips. However, you can still use <tt>limit</tt> followed to <tt>skip</tt>.


<hr>

<tt>&lt;b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).limit(<em>limit</em>)</b></tt><hr>



Limits the result to <em>limit</em> documents instead of the default 100.

Unlike with multiple explicit limits, <em>limit</em> will raise the implicit default limit imposed by <tt>within</tt>.


<hr>

<tt>&lt;b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).distance()</b></tt><hr>



This will add an attribute <tt>distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<hr>

<tt>&lt;b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).distance(<em>name</em>)</b></tt><hr>



This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

<b>Examples</b>



To get the nearst two locations:

    arango> db.geo.near(0,0).limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:22348544, _rev : 22348544, name : Name/-10/0, loc : [ -10, 0 ] } ]
 

If you need the distance as well, then you can use the <tt>distance</tt> operator:

    arango> db.geo.near(0,0).distance().limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] } ]
  




<a name="1SimpleQueryWithin"></a>
 <hr>

<tt>&lt;b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>)</b></tt><hr>



This will find all documents with in a given radius around the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<hr>

<tt>&lt;b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>) .distance()</b></tt><hr>



This will add an attribute <tt>_distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<hr>

<tt>&lt;b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>) .distance(<em>name</em>)</b></tt><hr>



This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

<b>Examples</b>



To find all documents within a radius of 2000 km use:

    arango> db.geo.within(0, 0, 2000 * 1000).distance().toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:24707840, _rev : 24707840, distance : 1111949.3, name : Name/0/-10, loc : [ 0, -10 ] },
      { _id : 131840:24838912, _rev : 24838912, distance : 1111949.3, name : Name/0/10, loc : [ 0, 10 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] },
      { _id : 131840:27198208, _rev : 27198208, distance : 1111949.3, name : Name/10/0, loc : [ 10, 0 ] },
      { _id : 131840:22414080, _rev : 22414080, distance : 1568520.6, name : Name/-10/10, loc : [ -10, 10 ] },
      { _id : 131840:27263744, _rev : 27263744, distance : 1568520.6, name : Name/10/10, loc : [ 10, 10 ] },
      { _id : 131840:22283008, _rev : 22283008, distance : 1568520.6, name : Name/-10/-10, loc : [ -10, -10 ] },
      { _id : 131840:27132672, _rev : 27132672, distance : 1568520.6, name : Name/10/-10, loc : [ 10, -10 ] } ]
  




<a name="1SimpleQueryGeo"></a>
 <hr>

<tt>&lt;b><em>collection</em>.geo(<em>location</em>)</b></tt><hr>



The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<hr>

<tt>&lt;b><em>collection</em>.geo(<em>location</em>, <tt>true</tt>)</b></tt><hr>



The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<hr>

<tt>&lt;b><em>collection</em>.geo(<em>latitude</em>, <em>longitude</em>)</b></tt><hr>



The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b>Examples</b>



Assume you have a location stored as list in the attribute <tt>home</tt> and a destination stored in the attribute <tt>work</tt>. Than you can use the <tt>geo</tt> operator to select, which coordinates to use in a near query.

    arango> for (i = -90;  i <= 90;  i += 10) {
    .......>   for (j = -180;  j <= 180;  j += 10) {
    .......>     db.complex.save({ name : "Name/" + i + "/" + j, 
    .......>                       home : [ i, j ], 
    .......>                       work : [ -i, -j ] });
    .......>   }
    .......> }
    
    arango> db.complex.near(0, 170).limit(5);
    exception in file '/simple-query' at 1018,5: an geo-index must be known
    
    arango> db.complex.ensureGeoIndex("home");
    arango> db.complex.near(0, 170).limit(5).toArray();
    [ { _id : 48834092:74655276, _rev : 74655276, name : Name/0/170, home : [ 0, 170 ], work : [ 0, -170 ] },
      { _id : 48834092:74720812, _rev : 74720812, name : Name/0/180, home : [ 0, 180 ], work : [ 0, -180 ] }, 
      { _id : 48834092:77080108, _rev : 77080108, name : Name/10/170, home : [ 10, 170 ], work : [ -10, -170 ] },
      { _id : 48834092:72230444, _rev : 72230444, name : Name/-10/170, home : [ -10, 170 ], work : [ 10, -170 ] },
      { _id : 48834092:72361516, _rev : 72361516, name : Name/0/-180, home : [ 0, -180 ], work : [ 0, 180 ] } ]      
    
    arango> db.complex.geo("work").near(0, 170).limit(5);
    exception in file '/simple-query' at 1018,5: an geo-index must be known
    
    arango> db.complex.ensureGeoIndex("work");
    arango> db.complex.geo("work").near(0, 170).limit(5).toArray();
    [ { _id : 48834092:72427052, _rev : 72427052, name : Name/0/-170, home : [ 0, -170 ], work : [ 0, 170 ] }, 
      { _id : 48834092:72361516, _rev : 72361516, name : Name/0/-180, home : [ 0, -180 ], work : [ 0, 180 ] }, 
      { _id : 48834092:70002220, _rev : 70002220, name : Name/-10/-170, home : [ -10, -170 ], work : [ 10, 170 ] }, 
      { _id : 48834092:74851884, _rev : 74851884, name : Name/10/-170, home : [ 10, -170 ], work : [ -10, 170 ] }, 
      { _id : 48834092:74720812, _rev : 74720812, name : Name/0/180, home : [ 0, 180 ], work : [ 0, -180 ] } ]
  




<a name="1SimpleQueriesEdgesQueries"></a>

## Edges Queries

<a name="1SimpleQueryEdges"></a>
 <hr>

<tt>&lt;b><em>edge-collection</em>.edges(<em>vertex</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges starting from (outbound) or ending in (inbound) <em>vertex</em>.

<hr>

<tt>&lt;b><em>edge-collection</em>.edges(<em>vertices</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges starting from (outbound) or ending in (inbound) a document from <em>vertices</em>, which must a list of documents or document handles.

<b>Examples</b>



    arango> edges.relation.edges("86294/1593622");
    [
      {
        "_id" : "1659158/3100950", 
        "_rev" : 3100950, 
        "_from" : "86294/1528086",
        "_to" : "86294/1593622", 
        "label" : "knows"
      }
    ]
 




<a name="1SimpleQueryInEdges"></a>
 <hr>

<tt>&lt;b><em>edge-collection</em>.inEdges(<em>vertex</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges ending in (inbound) <em>vertex</em>.

<hr>

<tt>&lt;b><em>edge-collection</em>.inEdges(<em>vertices</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges ending in (inbound) a document from <em>vertices</em>, which must a list of documents or document handles.

<b>Examples</b>



    arango> edges.relation.inEdges("86294/1528086");
    [ ]
    arango> edges.relation.inEdges("86294/1593622");
    [
      {
        "_id" : "1659158/3100950",
        "_rev" : 3100950, 
        "_from" : "86294/1528086",
        "_to" : "86294/1593622",
        "label" :
        "knows"
      }
    ]
 




<a name="1SimpleQueryOutEdges"></a>
 <hr>

<tt>&lt;b><em>edge-collection</em>.outEdges(<em>vertex</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges starting from (outbound) <em>vertices</em>.

<hr>

<tt>&lt;b><em>edge-collection</em>.outEdges(<em>vertices</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges starting from (outbound) a document from <em>vertices</em>, which must a list of documents or document handles.

<b>Examples</b>



    arango> edges.relation.outEdges("86294/1528086");
    [
      {
        "_id" : "1659158/3100950",
        "_rev" : 3100950,
        "_from" : "86294/1528086",
        "_to" : "86294/1593622",
        "label" :
        "knows"
      }
    ]
    arango> edges.relation.outEdges("86294/1593622");
    [ ]
 




<a name="1SimpleQueriesPagination"></a>

## Pagination

If, for example, you display the result of a user search, then you are in general not interested in the completed result set, but only the first 10 or so documents. Or maybe the next 10 documents for the second page. In this case, you can the <tt>skip</tt> and <tt>limit</tt> operators. These operators work like LIMIT in MySQL.

<tt>skip</tt> used together with <tt>limit</tt> can be used to implement pagination. The <tt>skip</tt> operator skips over the first n documents. So, in order to create result pages with 10 result documents per page, you can use <tt>skip(n * 10).limit(10)</tt> to access the 10 documents on the n.th page. This result should be sorted, so that the pagination works in a predicable way.

<a name="1SimpleQueryLimit"></a>
 <hr>

<tt>&lt;b><em>query</em>.limit(<em>number</em>)</b></tt><hr>

 Limits a result to the first <em>number</em> documents. Specifying a limit of <tt>0</tt> returns no documents at all. If you do not need a limit, just do not add the limit operator. The limit must be non-negative.

In general the input to <tt>limit</tt> should be sorted. Otherwise it will be unclear which documents are used in the result set.

<b>Examples</b>



    arango> db.five.all().toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 },
      { _id : 159896:1863832, _rev : 1863832, doc : 4 },
      { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]
    
    arango> db.five.all().limit(2).toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 } ]
    
    arango> db.five.all().limit(-2);
    [ { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]
 




<a name="1SimpleQuerySkip"></a>
 <hr>

<tt>&lt;b><em>query</em>.skip(<em>number</em>)</b></tt><hr>

 Skips the first <em>number</em> documents. If <em>number</em> is positive, then skip the number of documents. If <em>number</em> is negative, then the total amount N of documents must be known and the results starts at position (N + <em>number</em>).

In general the input to <tt>limit</tt> should be sorted. Otherwise it will be unclear which documents are used in the result set.

<b>Examples</b>



    arango> db.five.all().toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 },
      { _id : 159896:1863832, _rev : 1863832, doc : 4 },
      { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]
    
    arango> db.five.all().skip(3).toArray();
    [ { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]
 




<a name="1SimpleQueriesCursor"></a>

## Sequential Access and Cursors

<a name="1SimpleQueryHasNext"></a>
 <hr>

<tt>&lt;b><em>cursor</em>.hasNext()</b></tt><hr>

 The <tt>hasNext</tt> operator returns <tt>true</tt>, then the cursor still has documents. In this case the next document can be accessed using the <tt>next</tt> operator, which will advance the cursor.

<b>Examples</b>



    arango> var a = db.five.all();
    arango> while (a.hasNext()) print(a.next());
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
    { _id : 159896:1732760, _rev : 1732760, doc : 2 }
    { _id : 159896:1863832, _rev : 1863832, doc : 4 }
    { _id : 159896:1667224, _rev : 1667224, doc : 1 }
    { _id : 159896:1929368, _rev : 1929368, doc : 5 }
 




<a name="1SimpleQueryNext"></a>
 <hr>

<tt>&lt;b><em>cursor</em>.next()</b></tt><hr>

 If the <tt>hasNext</tt> operator returns <tt>true</tt>, then the underlying cursor of the simple query still has documents. In this case the next document can be accessed using the <tt>next</tt> operator, which will advance the underlying cursor. If you use <tt>next</tt> on an exhausted cursor, then <tt>undefined</tt> is returned.

<b>Examples</b>



    arango> db.five.all().next();
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
 




<a name="1SimpleQueryDispose"></a>
 <hr>

<tt>&lt;b><em>cursor</em>.dispose()</b></tt><hr>

 If you are no longer interested in any further results, you should call <tt>dispose</tt> in order to free any resources associated with the cursor. After calling <tt>dispose</tt> you can no longer access the cursor. 




<a name="1SimpleQueryCount"></a>
 <hr>

<tt>&lt;b><em>cursor</em>.count()</b></tt><hr>

 The <tt>count</tt> operator counts the number of document in the result set and returns that number. The <tt>count</tt> operator ignores any limits and returns the total number of documents found.

Not all simple queries support counting. In this case <tt>null</tt> is returned.


<hr>

<tt>&lt;b><em>cursor</em>.count(<tt>true</tt>)</b></tt><hr>

 If the result set was limited by the <tt>limit</tt> operator or documents were skiped using the <tt>skip</tt> operator, the <tt>count</tt> operator with argument <tt>true</tt> will use the number of elements in the final result set - after applying <tt>limit</tt> and <tt>skip</tt>.

Not all simple queries support counting. In this case <tt>null</tt> is returned.


<b>Examples</b>



Ignore any limit:

    arango> db.five.all().limit(2).count();
    5


Counting any limit or skip:

    arango> db.five.all().limit(2).count(true);
    2
 


 


