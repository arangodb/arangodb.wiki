# Over the Wire Protocol

<hr>

 <ol><li>Querying and Managing Documents <ol><li><a href="RestDocument">REST Interface for Documents</a> <ol><li><a href="RestDocument#wiki-1RestDocumentRead">GET /document/<var>document-handle</var></a> </li><li><a href="RestDocument#wiki-1RestDocumentCreate">POST /document/collection=<var>collection-identifier</var></a> </li><li><a href="RestDocument#wiki-1RestDocumentUpdate">PUT /document/<var>document-handle</var></a> </li><li><a href="RestDocument#wiki-1RestDocumentDelete">DELETE /document/<var>document-handle</var></a> </li><li><a href="RestDocument#wiki-1RestDocumentHead">HEAD /document/<var>document-handle</var></a> </li><li><a href="RestDocument#wiki-1RestDocumentReadAll">GET /document?collection=<var>collection-identifier</var></a> </li></ol>
</li><li><a href="OTWP#wiki-1OTWPSimpleQueries">Simple Queries</a> <ol><li><a href="OTWP#wiki-1OTWPSimpleQueriesAll">PUT /_api/simple/all</a> </li><li><a href="OTWP#wiki-1OTWPSimpleQueriesByExample">PUT /_api/simple/by-example</a> </li><li><a href="OTWP#wiki-1OTWPSimpleQueriesNear">PUT /_api/simple/near</a> </li><li><a href="OTWP#wiki-1OTWPSimpleQueriesWithin">PUT /_api/simple/within</a> </li></ol>
</li><li>Queries and Cursors <ol><li><a href="RestCursor#wiki-1RestCursorPost">POST /_api/cursor</a> </li><li><a href="RestCursor#wiki-1RestCursorPut">PUT /_api/cursor/<var>cursor-identifier</var></a> </li><li><a href="RestCursor#wiki-1RestCursorDelete">DELETE /_api/cursor/<var>cursor-identifier</var></a> </li><li><a href="RestCursor#wiki-1RestQueryPost">POST /_api/query</a> </li></ol>
</li><li><a href="Key-Value">REST Interface for storing key-value pairs</a> <ol><li><a href="Key-Value#wiki-1Key-ValuePost">POST /_api/key/<var>collection-name</var>/<var>key</var></a> </li><li><a href="Key-Value#wiki-1Key-ValuePut">PUT /_api/key/<var>collection-name</var>/<var>key</var></a> </li><li><a href="Key-Value#wiki-1Key-ValueGet">GET /_api/key/<var>collection-name</var>/<var>key</var></a> </li><li><a href="Key-Value#wiki-1Key-ValueDelete">DELETE /_api/key/<var>collection-name</var>/<var>key</var></a> </li><li><a href="Key-Value#wiki-1Key-ValueSearch">GET /_api/keys/<var>collection-name</var>/<var>prefix</var></a> </li></ol>
</li></ol>
</li><li><a href="OTWP#wiki-1OTWPDatabase">Querying and Managing Collections</a> <ol><li><a href="OTWP#wiki-1OTWPDatabaseCollections">GET /_api/database/collections</a> </li><li><a href="OTWP#wiki-1OTWPDatabaseCollection">GET /_api/datebase/collection/<var>collection-identifier</var></a> </li><li><a href="OTWP#wiki-1OTWPDatabaseCollectionCreate">POST /_api/datebase/collection</a> </li></ol>
</li><li>Administration <ol><li>GET /_admin/database/collection/<em>collection-identifier</em> </li><li>POST /_admin/database/collection/<em>collection-identifier</em>/index </li><li>GET /_admin/database/collection/<em>collection-identifier</em>/indexes </li><li>GET /_admin/vocbase/collection/<em>collection-identifier</em>/index/<em>index-identifier</em> </li><li>DELETE /_admin/vocbase/collection/<em>collection-identifier</em>/index/<em>index-identifier</em> </li></ol>
</li></ol>



 <hr>



<a name="1OTWPSimpleQueries"></a>

## Simple Queries

<a name="1OTWPSimpleQueriesAll"></a>
<b>PUT /_api/simple/all</b>

Returns all documents of a collections. The call expects a JSON hash array as body with the following attributes:

<em>collection</em>

The identifier or name of the collection to query.

<em>skip</em> (optional)

The documents to skip in the query.

<em>limit</em> (optional)

The maximal amount of documents to return.

<b>Examples</b>



To get all documents (NEVER DO THAT!)

    curl --data @- -X PUT --dump - http://localhost:8530/_api/simple/all
    { "collection" : "examples" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    [
     {"_id":"189990:1631782","_rev":1631782,"hallo":"world"},
     {"_id":"189990:1975069","_rev":1975069,"world":"hallo"}
    ]


Limit the amount of documents using

    curl --data @- -X PUT --dump - http://localhost:8530/_api/simple/all
    { "collection" : "examples", "skip" : 1, "limit" : 1 }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    [ {"_id":"189990:1975069","_rev":1975069,"world":"hallo"} ]
 


 <hr>



<a name="1OTWPSimpleQueriesByExample"></a>
<b>PUT /_api/simple/by-example</b>

This will find all documents matching a given example.

The call expects a JSON hash array as body with the following attributes:

<em>collection</em>

The identifier or name of the collection to query.

<em>example</em>

The example.

<em>skip</em> (optional)

The documents to skip in the query.

<em>limit</em> (optional)

The maximal amount of documents to return.

<b>Examples</b>



    > curl --data @- -X PUT --dump - http://localhost:8530/_api/simple/by-example
    { "collection" : "five", "example" : { "b" : "One" } }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    [
     {"a":1,"b":"One","_id":"138663:1711527","_rev":1711527}
    ]
 


 <hr>



<a name="1OTWPSimpleQueriesNear"></a>
<b>PUT /_api/simple/near</b>

The default will find at most 100 documents near a given coordinate. The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached. It is possible to change the limit using the <em>limit</em> operator.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

The call expects a JSON hash array as body with the following attributes:

<em>collection</em>

The identifier or name of the collection to query.

<em>latitude</em>

The latitude of the coordinate.

<em>longitude</em>

The longitude of the coordinate.

<em>distance</em> (optional)

If given, the attribute key used to store the distance.

<em>skip</em> (optional)

The documents to skip in the query.

<em>limit</em> (optional)

The maximal amount of documents to return.

<em>geo</em> (optional)

If given, the identifier of the geo-index to use.

<b>Examples</b>



Without distance:

    > curl --data @- -X PUT --dump - http://localhost:8530/_api/simple/near
    { "collection" : "geo", "latitude" : 0, "longitude" : 0, "limit" : 3 }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    [
     {"_id":"154092:24861164","_rev":24861164,"name":"Name/0/0","loc":[0,0]},
     {"_id":"154092:24926700","_rev":24926700,"name":"Name/0/10","loc":[0,10]},
     {"_id":"154092:22436332","_rev":22436332,"name":"Name/-10/0","loc":[-10,0]}
    ]


With distance:

    > curl --data @- -X PUT --dump - http://localhost:8530/_api/simple/near
    { "collection" : "geo", "latitude" : 0, "longitude" : 0, "limit" : 3, "distance" : "DISTANCE" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    [
     {"_id":"154092:24861164","_rev":24861164,"DISTANCE":0,"name":"Name/0/0","loc":[0,0]},
     {"_id":"154092:24926700","_rev":24926700,"DISTANCE":1111949.27,"name":"Name/0/10","loc":[0,10]},
     {"_id":"154092:22436332","_rev":22436332,"DISTANCE":1111949.27,"name":"Name/-10/0","loc":[-10,0]}
    ]
 


 <hr>



<a name="1OTWPSimpleQueriesWithin"></a>
<b>PUT /_api/simple/within</b>

This will find all documents with in a given radius around the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

The call expects a JSON hash array as body with the following attributes:

<em>collection</em>

The identifier or name of the collection to query.

<em>latitude</em>

The latitude of the coordinate.

<em>longitude</em>

The longitude of the coordinate.

<em>radius</em>

The maximal radius.

<em>distance</em> (optional)

If given, the attribute key used to store the distance.

<em>skip</em> (optional)

The documents to skip in the query.

<em>limit</em> (optional)

The maximal amount of documents to return.

<em>geo</em> (optional)

If given, the identifier of the geo-index to use.

<b>Examples</b>



Without distance:

    > curl --data @- -X PUT --dump - http://localhost:8530/_api/simple/within
    { "collection" : "geo", "latitude" : 0, "longitude" : 0, "radius" : 2000000 }
    
    HTTP/1.1 200 OK
    content-type: application/json
    server: triagens GmbH High-Performance HTTP Server
    
    [
      {"_id":"154092:24861164","_rev":24861164,"name":"Name/0/0","loc":[0,0]},
      {"_id":"154092:24795628","_rev":24795628,"name":"Name/0/-10","loc":[0,-10]},
      {"_id":"154092:27285996","_rev":27285996,"name":"Name/10/0","loc":[10,0]},
      {"_id":"154092:22436332","_rev":22436332,"name":"Name/-10/0","loc":[-10,0]},
      {"_id":"154092:24926700","_rev":24926700,"name":"Name/0/10","loc":[0,10]},
      {"_id":"154092:27351532","_rev":27351532,"name":"Name/10/10","loc":[10,10]},
      {"_id":"154092:27220460","_rev":27220460,"name":"Name/10/-10","loc":[10,-10]},
      {"_id":"154092:22370796","_rev":22370796,"name":"Name/-10/-10","loc":[-10,-10]},
      {"_id":"154092:22501868","_rev":22501868,"name":"Name/-10/10","loc":[-10,10]}
    ]


With distance:

    > curl --data @- -X PUT --dump - http://localhost:8530/_api/simple/within
    { "collection" : "geo", "latitude" : 0, "longitude" : 0, "radius" : 2000000, "distance" : "DISTANCE" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    server: triagens GmbH High-Performance HTTP Server
    
    [
     {"_id":"154092:24861164","_rev":24861164,"DISTANCE":0,"name":"Name/0/0","loc":[0,0]},
     {"_id":"154092:24926700","_rev":24926700,"DISTANCE":1111949.2664455874,"name":"Name/0/10","loc":[0,10]},
     {"_id":"154092:24795628","_rev":24795628,"DISTANCE":1111949.2664455874,"name":"Name/0/-10","loc":[0,-10]},
     {"_id":"154092:27285996","_rev":27285996,"DISTANCE":1111949.2664455874,"name":"Name/10/0","loc":[10,0]},
     {"_id":"154092:22436332","_rev":22436332,"DISTANCE":1111949.2664455874,"name":"Name/-10/0","loc":[-10,0]},
     {"_id":"154092:22370796","_rev":22370796,"DISTANCE":1568520.556798576,"name":"Name/-10/-10","loc":[-10,-10]},
     {"_id":"154092:27351532","_rev":27351532,"DISTANCE":1568520.556798576,"name":"Name/10/10","loc":[10,10]},
     {"_id":"154092:22501868","_rev":22501868,"DISTANCE":1568520.556798576,"name":"Name/-10/10","loc":[-10,10]},
     {"_id":"154092:27220460","_rev":27220460,"DISTANCE":1568520.556798576,"name":"Name/10/-10","loc":[10,-10]}
    ]
 


 <hr>



<a name="1OTWPDatabase"></a>

## Querying and Managing Collections

<a name="1OTWPDatabaseCollections"></a>
<b>GET /_api/database/collections</b>

Returns all collections. The result is a list of objects with the following attributes:

<em>id</em>

The identifier of the collection.

<em>name</em>

The name of the collection.

<b>Examples</b>



    > curl -X GET --dump - http://localhost:8530/_api/database/collections
    HTTP/1.1 200 OK
    content-type: application/json
    
    [
      {"id":138663,"name":"five"},
      {"id":189990,"name":"examples"}
    ]
 


 <hr>



<a name="1OTWPDatabaseCollection"></a>
<b>GET /_api/database/collection/<em>collection-identifier</em></b>

The result is an objects with the following attributes:

<em>id</em>

The identifier of the collection.

<em>name</em>

The name of the collection.

<b>Examples</b>



Using a name:

    > curl -X GET --dump - http://localhost:8530/_api/database/collection/examples
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {"id":189990,"name":"examples","error":false,"code":200}


Using an identifier:

    > curl -X GET --dump - http://localhost:8530/_api/database/collection/189990
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {"id":189990,"name":"examples","error":false,"code":200}
 


 <hr>



<a name="1OTWPDatabaseCollectionCreate"></a>
<b>POST /_api/database/collection</b>

Creates a new collection. If the collection could be create, a <tt>HTTP 200</tt> is returned. If the collection already exists, a <tt>HTTP 409</tt> is returned.

The call expects a JSON hash array as body with the following attributes:

<em>name</em>

The name of the collection.

<em>waitForSync</em> (optional, default true)

If <em>waitForSync</em> is false, then creation of documents will not wait for the synchronization to file.

In case of success, returns information about the created collection:

<em>id</em>

The identifier of the collection.

<em>name</em>

The name of the collection.

<b>Examples</b>



Create a collection named test:

    > curl --data @- -X POST --dump - http://localhost:8530/_api/database/collection
    { "name" : "test" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {"id":0,"name":"test","error":false,"code":200}


Try it again:

    > curl --data @- -X POST --dump - http://localhost:8530/_api/database/collection
    { "name" : "test" }
    
    HTTP/1.1 0 (unknown HttpResponseCode)
    content-type: application/json
    
    {"error":true,"errorMessage":"collection already exists"}
 


 <hr>

 


