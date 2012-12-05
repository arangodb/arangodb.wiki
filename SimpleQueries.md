# Simple Queries



Simple queries can be used if the query condition is straight forward, i.e., a document reference, all documents, a query-by-example, or a simple geo query. In a simple query you can specify exactly one collection and one query criteria. In the following sections we describe the JavaScript shell interface for simple queries, which you can use within the ArangoDB shell and within actions and transactions. For other languages see the corresponding language API documentation.

If a query returns a cursor, then you can use  XMLMISSING hasNext XMLMISSING  and  XMLMISSING next XMLMISSING  to iterate over the result set or  XMLMISSING toArray XMLMISSING  to convert it to an array.

If the number of query results is expected to be big, it is possible to limit the amount of documents transferred between the server and the client to a specific value. This value is called <tt>batchSize</tt>. The <tt>batchSize</tt> can optionally be set before or when a simple query is executed. If the server has more documents than should be returned in a single batch, the server will set the <tt>hasMore</tt> attribute in the result. It will also return the id of the server-side cursor in the <tt>id</tt> attribute in the result. This id can be used with the cursor API to fetch any outstanding results from the server and dispose the server-side cursor afterwards.

The initial <tt>batchSize</tt> value can be set using the  XMLMISSING setBatchSize XMLMISSING  method that is available for each type of simple query, or when the simple query is executed using its  XMLMISSING execute XMLMISSING  method. If no <tt>batchSize</tt> value is specified, the server will pick a reasonable default value.

<ul><li><a href="SimpleQueries">Simple Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueriesQueries">Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryAll">collection.all</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryByExample">collection.byExample</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryFirstExample">collection.firstExample</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryRange">collection.range</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCollectionCount">collection.count</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryToArray">collection.toArray</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesGeoQueries">Geo Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryNear">collection.near</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryWithin">collection.within</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryGeo">collection.geo</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesPagination">Pagination</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryLimit">query.limit</a> </li><li><a href="SimpleQueries#wiki-1SimpleQuerySkip">query.skip</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesCursor">Sequential Access and Cursors</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryHasNext">query.hasNext</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryNext">query.next</a> </li><li><a href="SimpleQueries#wiki-1SimpleQuerySetBatchSize">query.setBatchSize</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryGetBatchSize">query.getBatchSize</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryExecute">query.execute</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryDispose">query.dispose</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCount">query.count</a> </li></ul>
</li></ul>
</li></ul>


  

<a name="1SimpleQueriesQueries"></a>

## Queries

<a name="1SimpleQueryAll"></a>
 XMLMISSING all() XMLMISSING 

Selects all documents of a collection and returns a cursor. You can use  XMLMISSING toArray XMLMISSING ,  XMLMISSING next XMLMISSING , or  XMLMISSING hasNext XMLMISSING  to access the result. The result can be limited using the  XMLMISSING skip XMLMISSING  and  XMLMISSING limit XMLMISSING  operator.



Use  XMLMISSING toArray XMLMISSING  to get all documents at once:

    arango> db.five.all().toArray();
    [ { _id : 159896:1798296, _rev : 1798296, doc : 3 },
      { _id : 159896:1732760, _rev : 1732760, doc : 2 },
      { _id : 159896:1863832, _rev : 1863832, doc : 4 },
      { _id : 159896:1667224, _rev : 1667224, doc : 1 },
      { _id : 159896:1929368, _rev : 1929368, doc : 5 } ]


Use  XMLMISSING next XMLMISSING  to loop over all documents:

    arango> var a = db.five.all();
    arango> while (a.hasNext()) print(a.next());
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
    { _id : 159896:1732760, _rev : 1732760, doc : 2 }
    { _id : 159896:1863832, _rev : 1863832, doc : 4 }
    { _id : 159896:1667224, _rev : 1667224, doc : 1 }
    { _id : 159896:1929368, _rev : 1929368, doc : 5 }
 



<a name="1SimpleQueryByExample"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .byExample( XMLMISSING example XMLMISSING ) XMLMISSING 

Selects all documents of a collection that match the specified example and returns a cursor.

You can use  XMLMISSING toArray XMLMISSING ,  XMLMISSING next XMLMISSING , or  XMLMISSING hasNext XMLMISSING  to access the result. The result can be limited using the  XMLMISSING skip XMLMISSING  and  XMLMISSING limit XMLMISSING  operator.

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

 XMLMISSING  XMLMISSING collection XMLMISSING .byExample( XMLMISSING path1 XMLMISSING ,  XMLMISSING value1 XMLMISSING , ...) XMLMISSING 

As alternative you can supply a list of paths and values.



Use  XMLMISSING toArray XMLMISSING  to get all documents at once:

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


Use  XMLMISSING next XMLMISSING  to loop over all documents:

    arango> var a = db.users.select( {"name" : "Peter" } );
    arango> while (a.hasNext()) print(a.next());
    { "id" : 323, "name" : "Peter", "_id" : "553063885:554702285" } 
    { "id" : 535, "name" : "Peter", "_id" : "553063885:554636749" }
 



<a name="1SimpleQueryFirstExample"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .firstExample( XMLMISSING example XMLMISSING ) XMLMISSING 

Returns the a document of a collection that match the specified example or <tt>null</tt>. The example must be specified as paths and values. See  XMLMISSING byExample XMLMISSING  for details.

 XMLMISSING  XMLMISSING collection XMLMISSING .firstExample( XMLMISSING path1 XMLMISSING ,  XMLMISSING value1 XMLMISSING , ...) XMLMISSING 

As alternative you can supply a list of paths and values.



    arango> db.users.firstExample("name", 1237);
    { "_id" : "100225/83049373", "_rev" : 83049373, "name" : 1237 }
 



<a name="1SimpleQueryRange"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .range( XMLMISSING attribute XMLMISSING ,  XMLMISSING left XMLMISSING ,  XMLMISSING right XMLMISSING ) XMLMISSING 

Selects all documents of a collection such that the  XMLMISSING attribute XMLMISSING  is greater or equal than  XMLMISSING left XMLMISSING  and strictly less than  XMLMISSING right XMLMISSING .

You can use  XMLMISSING toArray XMLMISSING ,  XMLMISSING next XMLMISSING , or  XMLMISSING hasNext XMLMISSING  to access the result. The result can be limited using the  XMLMISSING skip XMLMISSING  and  XMLMISSING limit XMLMISSING  operator.

An attribute name of the form <tt>a.b</tt> is interpreted as attribute path, not as attribute.

For range queries it is required that a skiplist index is present for the queried attribute. If no skiplist index is present on the attribute, an error will be thrown.



Use  XMLMISSING toArray XMLMISSING  to get all documents at once:

    arangod> l = db.skip.range("age", 10, 13).toArray();
    [
      { "_id" : "2097590/4260278", "_rev" : 4260278, "age" : 10 },
      { "_id" : "2097590/4325814", "_rev" : 4325814, "age" : 11 }, 
      { "_id" : "2097590/4391350", "_rev" : 4391350, "age" : 12 }
    ]
 



<a name="1SimpleQueryCollectionCount"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .count() XMLMISSING 

Returns the number of living documents in the collection.



    arango> db.users.count();
    10001
 



<a name="1SimpleQueryToArray"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .toArray() XMLMISSING 

Converts the collection into an array of documents. Never use this call in a production environment. 



<a name="1SimpleQueriesGeoQueries"></a>

## Geo Queries

The ArangoDB allows to select documents based on geographic coordinates. In order for this to work, a geo-spatial index must be defined. This index will use a very elaborate algorithm to lookup neighbors that is a magnitude faster than a simple R* index.

In general a geo coordinate is a pair of latitude and longitude. This can either be an list with two elements like <tt>[-10, +30]</tt> (latitude first, followed by longitude) or an object like <tt>{lon: -10, lat: +30}</tt>. In order to find all documents within a given radius around a coordinate use the  XMLMISSING within XMLMISSING  operator. In order to find all documents near a given document use the  XMLMISSING near XMLMISSING  operator.

It is possible to define more than one geo-spatial index per collection. In this case you must give a hint using the  XMLMISSING geo XMLMISSING  operator which of indexes should be used in a query.

<a name="1SimpleQueryNear"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .near( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ) XMLMISSING 

The default will find at most 100 documents near the coordinate ( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ). The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached. It is possible to change the limit using the  XMLMISSING limit XMLMISSING  operator.

In order to use the  XMLMISSING near XMLMISSING  operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the  XMLMISSING geo XMLMISSING  operator to select a particular index.

 XMLMISSING near XMLMISSING  does not support negative skips. However, you can still use  XMLMISSING limit XMLMISSING  followed to  XMLMISSING skip XMLMISSING .


 XMLMISSING  XMLMISSING collection XMLMISSING .near( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ).limit( XMLMISSING limit XMLMISSING ) XMLMISSING 

Limits the result to  XMLMISSING limit XMLMISSING  documents instead of the default 100.

Unlike with multiple explicit limits,  XMLMISSING limit XMLMISSING  will raise the implicit default limit imposed by  XMLMISSING within XMLMISSING .


 XMLMISSING  XMLMISSING collection XMLMISSING .near( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ).distance() XMLMISSING 

This will add an attribute <tt>distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

 XMLMISSING  XMLMISSING collection XMLMISSING .near( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ).distance( XMLMISSING name XMLMISSING ) XMLMISSING 

This will add an attribute  XMLMISSING name XMLMISSING  to all documents returned, which contains the distance between the given point and the document in meter.



To get the nearst two locations:

    arango> db.geo.near(0,0).limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:22348544, _rev : 22348544, name : Name/-10/0, loc : [ -10, 0 ] } ]


If you need the distance as well, then you can use the  XMLMISSING distance XMLMISSING  operator:

    arango> db.geo.near(0,0).distance().limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] } ]
 



<a name="1SimpleQueryWithin"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .within( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ,  XMLMISSING radius XMLMISSING ) XMLMISSING 

This will find all documents with in a given radius around the coordinate ( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ). The returned list is sorted by distance.

In order to use the  XMLMISSING within XMLMISSING  operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the  XMLMISSING geo XMLMISSING  operator to select a particular index.

 XMLMISSING  XMLMISSING collection XMLMISSING .within( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ,  XMLMISSING radius XMLMISSING ).distance() XMLMISSING 

This will add an attribute <tt>_distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

 XMLMISSING  XMLMISSING collection XMLMISSING .within( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ,  XMLMISSING radius XMLMISSING ).distance( XMLMISSING name XMLMISSING ) XMLMISSING 

This will add an attribute  XMLMISSING name XMLMISSING  to all documents returned, which contains the distance between the given point and the document in meter.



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
 XMLMISSING  XMLMISSING collection XMLMISSING .geo( XMLMISSING location XMLMISSING ) XMLMISSING 

The next  XMLMISSING near XMLMISSING  or  XMLMISSING within XMLMISSING  operator will use the specific geo-spatial index.

 XMLMISSING  XMLMISSING collection XMLMISSING .geo( XMLMISSING location XMLMISSING , <tt>true</tt>) XMLMISSING 

The next  XMLMISSING near XMLMISSING  or  XMLMISSING within XMLMISSING  operator will use the specific geo-spatial index.

 XMLMISSING  XMLMISSING collection XMLMISSING .geo( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ) XMLMISSING 

The next  XMLMISSING near XMLMISSING  or  XMLMISSING within XMLMISSING  operator will use the specific geo-spatial index.



Assume you have a location stored as list in the attribute <tt>home</tt> and a destination stored in the attribute <tt>work</tt>. Than you can use the  XMLMISSING geo XMLMISSING  operator to select, which coordinates to use in a near query.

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

If, for example, you display the result of a user search, then you are in general not interested in the completed result set, but only the first 10 or so documents. Or maybe the next 10 documents for the second page. In this case, you can the  XMLMISSING skip XMLMISSING  and  XMLMISSING limit XMLMISSING  operators. These operators work like LIMIT in MySQL.

 XMLMISSING skip XMLMISSING  used together with  XMLMISSING limit XMLMISSING  can be used to implement pagination. The  XMLMISSING skip XMLMISSING  operator skips over the first n documents. So, in order to create result pages with 10 result documents per page, you can use <tt>skip(n * 10).limit(10)</tt> to access the 10 documents on the n.th page. This result should be sorted, so that the pagination works in a predicable way.

<a name="1SimpleQueryLimit"></a>
 XMLMISSING  XMLMISSING query XMLMISSING .limit( XMLMISSING number XMLMISSING ) XMLMISSING 

Limits a result to the first  XMLMISSING number XMLMISSING  documents. Specifying a limit of <tt>0</tt> returns no documents at all. If you do not need a limit, just do not add the limit operator. The limit must be non-negative.

In general the input to  XMLMISSING limit XMLMISSING  should be sorted. Otherwise it will be unclear which documents are used in the result set.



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
 XMLMISSING  XMLMISSING query XMLMISSING .skip( XMLMISSING number XMLMISSING ) XMLMISSING 

Skips the first  XMLMISSING number XMLMISSING  documents. If  XMLMISSING number XMLMISSING  is positive, then skip the number of documents. If  XMLMISSING number XMLMISSING  is negative, then the total amount N of documents must be known and the results starts at position (N +  XMLMISSING number XMLMISSING ).

In general the input to  XMLMISSING limit XMLMISSING  should be sorted. Otherwise it will be unclear which documents are used in the result set.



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
 XMLMISSING  XMLMISSING cursor XMLMISSING .hasNext() XMLMISSING 

The  XMLMISSING hasNext XMLMISSING  operator returns <tt>true</tt>, then the cursor still has documents. In this case the next document can be accessed using the  XMLMISSING next XMLMISSING  operator, which will advance the cursor.



    arango> var a = db.five.all();
    arango> while (a.hasNext()) print(a.next());
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
    { _id : 159896:1732760, _rev : 1732760, doc : 2 }
    { _id : 159896:1863832, _rev : 1863832, doc : 4 }
    { _id : 159896:1667224, _rev : 1667224, doc : 1 }
    { _id : 159896:1929368, _rev : 1929368, doc : 5 }
 



<a name="1SimpleQueryNext"></a>
 XMLMISSING  XMLMISSING cursor XMLMISSING .next() XMLMISSING 

If the  XMLMISSING hasNext XMLMISSING  operator returns <tt>true</tt>, then the underlying cursor of the simple query still has documents. In this case the next document can be accessed using the  XMLMISSING next XMLMISSING  operator, which will advance the underlying cursor. If you use  XMLMISSING next XMLMISSING  on an exhausted cursor, then <tt>undefined</tt> is returned.



    arango> db.five.all().next();
    { _id : 159896:1798296, _rev : 1798296, doc : 3 }
 



<a name="1SimpleQuerySetBatchSize"></a>
 XMLMISSING  XMLMISSING cursor XMLMISSING .setBatchSize( XMLMISSING number XMLMISSING ) XMLMISSING 

Sets the batch size for queries. The batch size determines how many results are at most transferred from the server to the client in one chunk. 



<a name="1SimpleQueryGetBatchSize"></a>
 XMLMISSING  XMLMISSING cursor XMLMISSING .getBatchSize() XMLMISSING 

Returns the batch size for queries. If the returned value is undefined, the server will determine a sensible batch size for any following requests. 



<a name="1SimpleQueryExecute"></a>
 XMLMISSING  XMLMISSING query XMLMISSING .execute( XMLMISSING batchSize XMLMISSING ) XMLMISSING 

Executes a simple query. If the optional  XMLMISSING batchSize XMLMISSING  value is specified, the server will return at most  XMLMISSING batchSize XMLMISSING  values in one roundtrip. The  XMLMISSING batchSize XMLMISSING  cannot be adjusted after the query is first executed.

Note that there is no need to explicitly call the execute method if another means of fetching the query results is chosen. The following two approaches lead to the same result: <pre>result = db.users.all().toArray();
q = db.users.all(); q.execute(); result = [ ]; while (q.hasNext()) { result.push(q.next()); }
</pre>

The following two alternatives both use a  XMLMISSING batchSize XMLMISSING  and return the same result: <pre>q = db.users.all(); q.setBatchSize(20); q.execute(); while (q.hasNext()) { print(q.next()); }
q = db.users.all(); q.execute(20); while (q.hasNext()) { print(q.next()); }
</pre> 



<a name="1SimpleQueryDispose"></a>
 XMLMISSING  XMLMISSING cursor XMLMISSING .dispose() XMLMISSING 

If you are no longer interested in any further results, you should call  XMLMISSING dispose XMLMISSING  in order to free any resources associated with the cursor. After calling  XMLMISSING dispose XMLMISSING  you can no longer access the cursor. 



<a name="1SimpleQueryCount"></a>
 XMLMISSING  XMLMISSING cursor XMLMISSING .count() XMLMISSING 

The  XMLMISSING count XMLMISSING  operator counts the number of document in the result set and returns that number. The  XMLMISSING count XMLMISSING  operator ignores any limits and returns the total number of documents found.

Not all simple queries support counting. In this case <tt>null</tt> is returned.


 XMLMISSING  XMLMISSING cursor XMLMISSING .count(<tt>true</tt>) XMLMISSING 

If the result set was limited by the  XMLMISSING limit XMLMISSING  operator or documents were skiped using the  XMLMISSING skip XMLMISSING  operator, the  XMLMISSING count XMLMISSING  operator with argument <tt>true</tt> will use the number of elements in the final result set - after applying  XMLMISSING limit XMLMISSING  and  XMLMISSING skip XMLMISSING .

Not all simple queries support counting. In this case <tt>null</tt> is returned.




Ignore any limit:

    arango> db.five.all().limit(2).count();
    5


Counting any limit or skip:

    arango> db.five.all().limit(2).count(true);
    2
 

 


