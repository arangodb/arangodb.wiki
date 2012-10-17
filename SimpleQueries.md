# Simple Queries

Simple queries can be used if the query condition is straight forward, i.e., a document reference, all documents, a query-by-example, or a simple geo query. In a simple query you can specify exactly one collection and one query criteria. In the following sections we describe the JavaScript shell interface for simple queries, which you can use within the ArangoDB shell and within actions and transactions. For other languages see the corresponding language API documentation.

If a query returns a cursor, then you can use <tt>hasNext</tt> and <tt>next</tt> to iterate over the result set or <tt>toArray</tt> to convert it to an array.

If the number of query results is expected to be big, it is possible to limit the amount of documents transferred between the server and the client to a specific value. This value is called <tt>batchSize</tt>. The <tt>batchSize</tt> can optionally be set before or when a simple query is executed. If the server has more documents than should be returned in a single batch, the server will set the <tt>hasMore</tt> attribute in the result. It will also return the id of the server-side cursor in the <tt>id</tt> attribute in the result. This id can be used with the cursor API to fetch any outstanding results from the server and dispose the server-side cursor afterwards.

The initial <tt>batchSize</tt> value can be set using the <tt>setBatchSize</tt> method that is available for each type of simple query, or when the simple query is executed using its <tt>execute</tt> method. If no <tt>batchSize</tt> value is specified, the server will pick a reasonable default value.

<hr>

<ul><li><a href="SimpleQueries">Simple Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueriesQueries">Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryAll">collection.all</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryByExample">collection.byExample</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryFirstExample">collection.firstExample</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryRange">collection.range</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCollectionCount">collection.count</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryToArray">collection.toArray</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesGeoQueries">Geo Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryNear">collection.near</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryWithin">collection.within</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryGeo">collection.geo</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesPagination">Pagination</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryLimit">query.limit</a> </li><li><a href="SimpleQueries#wiki-1SimpleQuerySkip">query.skip</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesCursor">Sequential Access and Cursors</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryHasNext">query.hasNext</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryNext">query.next</a> </li><li><a href="SimpleQueries#wiki-1SimpleQuerySetBatchSize">query.setBatchSize</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryGetBatchSize">query.getBatchSize</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryExecute">query.execute</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryDispose">query.dispose</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCount">query.count</a> </li></ul>
</li></ul>
</li></ul>



 <hr>

 

<a name="1SimpleQueriesQueries"></a>

## Queries

<a name="1SimpleQueryAll"></a>
 <hr>

<tt><b>all()</b></tt><hr>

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

<tt><b><em>collection</em>.byExample(<em>example</em>)</b></tt><hr>

 Selects all documents of a collection that match the specified example and returns a cursor.

You can use <tt>toArray</tt>, <tt>next</tt>, or <tt>hasNext</tt> to access the result. The result can be limited using the <tt>skip</tt> and <tt>limit</tt> operator.

An attribute name of the form <tt>a.b</tt> is interpreted as attribute path, not as attribute. If you use

<tt>{ a : { c : 1 } }</tt>

as example, then you will find all documents, such that the attribute <tt>a</tt> contains a document of the form <tt>{c : 1 }</tt>. E.g., the document

<tt>{ a : { c : 1 }, b : 1 }</tt>

will match, but the document

<tt>{ a : { c : 1, b : 1 } }</tt>

will not.

However, if you use

<tt>{ a.c : 1 }</tt>,

then you will find all documents, which contain a sub-document in <tt>a</tt> that has an attribute <tt>c</tt> of value <tt>1</tt>. E.g., both documents

<tt>{ a : { c : 1 }, b : 1 }</tt> and

<tt>{ a : { c : 1, b : 1 } }</tt>

will match.

<hr>

<tt><b><em>collection</em>.byExample(<em>path1</em>, <em>value1</em>, ...)</b></tt><hr>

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

<tt><b><em>collection</em>.firstExample(<em>example</em>)</b></tt><hr>

 Returns the a document of a collection that match the specified example or <tt>null</tt>. The example must be specified as paths and values. See <tt>byExample</tt> for details.

<hr>

<tt><b><em>collection</em>.firstExample(<em>path1</em>, <em>value1</em>, ...)</b></tt><hr>

 As alternative you can supply a list of paths and values.

<b>Examples</b>



    arango> db.users.firstExample("name", 1237);
    { "_id" : "100225/83049373", "_rev" : 83049373, "name" : 1237 }
  




<a name="1SimpleQueryRange"></a>
 <hr>

<tt><b><em>collection</em>.range(<em>attribute</em>, <em>left</em>, <em>right</em>)</b></tt><hr>

 Selects all documents of a collection such that the <em>attribute</em> is greater or equal than <em>left</em> and strictly less than <em>right</em>.

You can use <tt>toArray</tt>, <tt>next</tt>, or <tt>hasNext</tt> to access the result. The result can be limited using the <tt>skip</tt> and <tt>limit</tt> operator.

An attribute name of the form <tt>a.b</tt> is interpreted as attribute path, not as attribute.

<b>Examples</b>



Use <tt>toArray</tt> to get all documents at once:

    arangod> l = db.skip.range("age", 10, 13).toArray();
    [
      { "_id" : "2097590/4260278", "_rev" : 4260278, "age" : 10 },
      { "_id" : "2097590/4325814", "_rev" : 4325814, "age" : 11 }, 
      { "_id" : "2097590/4391350", "_rev" : 4391350, "age" : 12 }
    ]
  




<a name="1SimpleQueryCollectionCount"></a>
 <hr>

<tt><b><em>collection</em>.count()</b></tt><hr>

 Returns the number of living documents in the collection.

<b>Examples</b>



    arango> db.users.count();
    10001
 




<a name="1SimpleQueryToArray"></a>
 <hr>

<tt><b><em>collection</em>.toArray()</b></tt><hr>

 Converts the collection into an array of documents. Never use this call in a production environment. 




<a name="1SimpleQueriesGeoQueries"></a>

## Geo Queries

The ArangoDB allows to select documents based on geographic coordinates. In order for this to work, a geo-spatial index must be defined. This index will use a very elaborate algorithm to lookup neighbors that is a magnitude faster than a simple R* index.

In general a geo coordinate is a pair of latitude and longitude. This can either be an list with two elements like <tt>[-10, +30]</tt> (latitude first, followed by longitude) or an object like <tt>{lon: -10, lat: +30}</tt>. In order to find all documents within a given radius around a coordinate use the <tt>within</tt> operator. In order to find all documents near a given document use the <tt>near</tt> operator.

It is possible to define more than one geo-spatial index per collection. In this case you must give a hint using the <tt>geo</tt> operator which of indexes should be used in a query.

<a name="1SimpleQueryNear"></a>
 <hr>

<tt><b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>)</b></tt><hr>



The default will find at most 100 documents near the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached. It is possible to change the limit using the <em>limit</em> operator.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<tt>near</tt> does not support negative skips. However, you can still use <tt>limit</tt> followed to <tt>skip</tt>.


<hr>

<tt><b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).limit(<em>limit</em>)</b></tt><hr>



Limits the result to <em>limit</em> documents instead of the default 100.

Unlike with multiple explicit limits, <em>limit</em> will raise the implicit default limit imposed by <tt>within</tt>.


<hr>

<tt><b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).distance()</b></tt><hr>



This will add an attribute <tt>distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<hr>

<tt><b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).distance(<em>name</em>)</b></tt><hr>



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

<tt><b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>)</b></tt><hr>



This will find all documents with in a given radius around the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<hr>

<tt><b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>) .distance()</b></tt><hr>



This will add an attribute <tt>_distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<hr>

<tt><b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>) .distance(<em>name</em>)</b></tt><hr>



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

<tt><b><em>collection</em>.geo(<em>location</em>)</b></tt><hr>



The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<hr>

<tt><b><em>collection</em>.geo(<em>location</em>, <tt>true</tt>)</b></tt><hr>



The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<hr>

<tt><b><em>collection</em>.geo(<em>latitude</em>, <em>longitude</em>)</b></tt><hr>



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
  




<a name="1SimpleQueriesPagination"></a>

## Pagination

If, for example, you display the result of a user search, then you are in general not interested in the completed result set, but only the first 10 or so documents. Or maybe the next 10 documents for the second page. In this case, you can the <tt>skip</tt> and <tt>limit</tt> operators. These operators work like LIMIT in MySQL.

<tt>skip</tt> used together with <tt>limit</tt> can be used to implement pagination. The <tt>skip</tt> operator skips over the first n documents. So, in order to create result pages with 10 result documents per page, you can use <tt>skip(n * 10).limit(10)</tt> to access the 10 documents on the n.th page. This result should be sorted, so that the pagination works in a predicable way.

<a name="1SimpleQueryLimit"></a>
 <hr>

<tt><b><em>query</em>.limit(<em>number</em>)</b></tt><hr>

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

<tt><b><em>query</em>.skip(<em>number</em>)</b></tt><hr>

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

<tt><b><em>cursor</em>.hasNext()</b></tt><hr>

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

<tt><b><em>cursor</em>.next()</b></tt><hr>

 If the <tt>hasNext</tt> operator returns <tt>true</tt>, then the underlying cursor of the simple query still has documents. In this case the next document can be accessed using the <tt>next</tt> operator, which will advance the underlying cursor. If you use <tt>next</tt> on an exhausted cursor, then <tt>undefined</tt> is returned.

<b>Examples</b>



    arango> db.five.all().next();
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
 




<a name="1SimpleQuerySetBatchSize"></a>
 <hr>

<tt><b><em>cursor</em>.setBatchSize(<em>number</em>)</b></tt><hr>

 Sets the batch size for queries. The batch size determines how many results are at most transferred from the server to the client in one chunk. 




<a name="1SimpleQueryGetBatchSize"></a>
 <hr>

<tt><b><em>cursor</em>.getBatchSize()</b></tt><hr>

 Returns the batch size for queries. If the returned value is undefined, the server will determine a sensible batch size for any following requests. 




<a name="1SimpleQueryExecute"></a>
 <hr>

<tt><b><em>query</em>.execute(<em>batchSize</em>)</b></tt><hr>

 Executes a simple query. If the optional <em>batchSize</em> value is specified, the server will return at most <tt>batchSize</tt> values in one roundtrip. The <em>batchSize</em> cannot be adjusted after the query is first executed.

Note that there is no need to explicitly call the execute method if another means of fetching the query results is chosen. The following two approaches lead to the same result: <pre> result = db.users.all().toArray();
 q = db.users.all(); q.execute(); result = [ ]; while (q.hasNext()) { result.push(q.next()); }
</pre>

The following two alternatives both use a <em>batchSize</em> and return the same result: <pre> q = db.users.all(); q.setBatchSize(20); q.execute(); while (q.hasNext()) { print(q.next()); }
 q = db.users.all(); q.execute(20); while (q.hasNext()) { print(q.next()); }
</pre> 




<a name="1SimpleQueryDispose"></a>
 <hr>

<tt><b><em>cursor</em>.dispose()</b></tt><hr>

 If you are no longer interested in any further results, you should call <tt>dispose</tt> in order to free any resources associated with the cursor. After calling <tt>dispose</tt> you can no longer access the cursor. 




<a name="1SimpleQueryCount"></a>
 <hr>

<tt><b><em>cursor</em>.count()</b></tt><hr>

 The <tt>count</tt> operator counts the number of document in the result set and returns that number. The <tt>count</tt> operator ignores any limits and returns the total number of documents found.

Not all simple queries support counting. In this case <tt>null</tt> is returned.


<hr>

<tt><b><em>cursor</em>.count(<tt>true</tt>)</b></tt><hr>

 If the result set was limited by the <tt>limit</tt> operator or documents were skiped using the <tt>skip</tt> operator, the <tt>count</tt> operator with argument <tt>true</tt> will use the number of elements in the final result set - after applying <tt>limit</tt> and <tt>skip</tt>.

Not all simple queries support counting. In this case <tt>null</tt> is returned.


<b>Examples</b>



Ignore any limit:

    arango> db.five.all().limit(2).count();
    5


Counting any limit or skip:

    arango> db.five.all().limit(2).count(true);
    2
 


 


