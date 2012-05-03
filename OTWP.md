# Over the Wire Protocol

<hr>

 <ol><li>REST Interface <ol><li><a href="RestDocument">REST Interface for Documents</a> <ol><li><a href="RestDocument#wiki-1RestDocumentIntro">Documents, Identifiers, Handles</a> </li><li><a href="RestDocument#wiki-1RestDocumentResource">Address and ETag of an Document</a> </li><li><a href="RestDocument#wiki-1RestDocumentHttp">Working with Documents using REST</a> <ol><li><a href="RestDocument#wiki-1RestDocumentRead">GET /document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentCreate">POST /document?collection=collection-identifier</a> </li><li><a href="RestDocument#wiki-1RestDocumentUpdate">PUT /document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentDelete">DELETE /document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentHead">HEAD /document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentReadAll">GET /document?collection=collection-identifier</a> </li></ol>



  </li></ol>



  </li><li><a href="RestEdge">REST Interface for Edges</a> <ol><li><a href="RestEdge#wiki-1RestEdgeIntro">Documents, Identifiers, Handles</a> </li><li><a href="RestEdge#wiki-1RestEdgeResource">Address and ETag of an Edge</a> </li><li><a href="RestEdge#wiki-1RestEdgeHttp">Working with Edges using REST</a> <ol><li><a href="RestEdge#wiki-1RestEdgeRead">GET /edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeCreate">POST /edge?collection=collection-identifier&from=from-handle&to=to-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeUpdate">PUT /edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeDelete">DELETE /edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeHead">HEAD /edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeEdges">GET /edges/collection-identifier?vertex=vertex-handle&directory=direction</a> </li></ol>



  </li></ol>



  </li></ol>
</li><li>Light-Weight HTTP for Queries <ol><li><a href="HttpCursor">HTTP Interface for Cursors</a> <ol><li><a href="HttpCursor#wiki-1HttpCursorResults">Retrieving query results</a> <ol><li><a href="HttpCursor#wiki-1HttpCursorResultsSingle">Single roundtrip</a> </li><li><a href="HttpCursor#wiki-1HttpCursorResultsCursor">Using a Cursor</a> </li></ol>
</li><li><a href="HttpCursor#wiki-1HttpCursorHttp">Accessing Cursors via HTTP</a> <ol><li><a href="HttpCursor#wiki-1HttpCursorPost">POST /_api/cursor</a> </li><li><a href="HttpCursor#wiki-1HttpCursorPostQuery">POST /_api/query</a> </li><li><a href="HttpCursor#wiki-1HttpCursorPut">PUT /_api/cursor/cursor-identifier</a> </li><li><a href="HttpCursor#wiki-1HttpCursorDelete">DELETE /_api/cursor/cursor-identifier</a> </li></ol>



  </li></ol>



  </li><li><a href="HttpSimple">HTTP Interface for Simple Queries</a> <ol><li><a href="HttpSimple#wiki-1HttpSimpleIntro">Simple Queries</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleHttp">Working with Simples Queries using HTTP</a> <ol><li><a href="HttpSimple#wiki-1HttpSimpleAll">POST /_api/simple/all</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleNear">POST /_api/simple/near</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleWithin">POST /_api/simple/within</a> </li></ol>



  </li></ol>



  </li></ol>
</li><li>Light-Weight HTTP for Administration <ol><li><a href="HttpCollection">HTTP Interface for Collections</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionIntro">Collections</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionResource">Address of a Collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionHttp">Working with Collections using HTTP</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionConstructor">Creating and Deleting Collections</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionCreate">POST /_api/collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionDelete">DELETE /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionTruncate">PUT /_api/collection/collection-identifier/truncate</a> </li></ol>
</li><li><a href="HttpCollection#wiki-1HttpCollectionReading">Getting Information about a Collection</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/properties</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/count</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/figures</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionReadAll">GET /_api/collection/</a> </li></ol>
</li><li><a href="HttpCollection#wiki-1HttpCollectionChanging">Modifying a Collection</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionLoad">PUT /_api/collection/collection-identifier/load</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionUnload">PUT /_api/collection/collection-identifier/unload</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionProperties">PUT /_api/collection/collection-identifier/properties</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRename">PUT /_api/collection/collection-identifier/rename</a> </li></ol>
</li></ol>



  </li></ol>



  </li><li><a href="HttpIndex">HTTP Interface for Indexes</a> <ol><li><a href="HttpIndex#wiki-1HttpIndexIntro">Indexes</a> </li><li><a href="HttpIndex#wiki-1HttpIndexResource">Address of an Index</a> </li><li><a href="HttpIndex#wiki-1HttpIndexHttp">Working with Indexes using HTTP</a> <ol><li><a href="HttpIndex#wiki-1HttpIndexRead">GET /_api/index/index-handle</a> </li><li><a href="HttpIndex#wiki-1HttpIndexCreate">POST /_api/index?collection=collection-identifier</a> </li><li><a href="HttpIndex#wiki-1HttpIndexDelete">DELETE /_api/index/index-handle</a> </li><li><a href="HttpIndex#wiki-1HttpIndexReadAll">GET /_api/index?collection=index-handle</a> </li></ol>



  </li></ol>



  </li><li><a href="HttpSystem">HTTP Interface for Administration and Monitoring</a> <ol><li><a href="HttpSystem#wiki-1HttpSystemLog">GET /_admin/log</a> </li><li><a href="HttpSystem#wiki-1HttpSystemStatus">GET /_system/status</a> </li><li><a href="HttpSystem#wiki-1HtppSystemUserManagement">Front-End User Management</a> <ol><li><a href="HttpSystem#wiki-1HttpSystemUsers">GET /_admin/user-manager/users</a> </li><li><a href="HttpSystem#wiki-1HttpSystemUserGet">GET /_admin/user-manager/user/user-name</a> </li><li><a href="HttpSystem#wiki-1HttpSystemUserPost">POST /_admin/user-manager/user/user-name</a> </li></ol>
</li><li><a href="HttpSystem#wiki-1HtppSystemSessionManagement">Front-End Session Management</a> <ol><li><a href="HttpSystem#wiki-1HttpSystemSessionGet">POST /_admin/user-manager/session/sid</a> </li><li><a href="HttpSystem#wiki-1HttpSystemSessionPost">POST /_admin/user-manager/session</a> </li><li><a href="HttpSystem#wiki-1HttpSystemSessionLogin">PUT /_admin/user-manager/session/sid/login</a> </li><li><a href="HttpSystem#wiki-1HttpSystemSessionLogout">PUT /_admin/user-manager/session/sid/logout</a> </li><li><a href="HttpSystem#wiki-1HttpSystemSessionPassword">PUT /_admin/user-manager/session/sid/password</a> </li></ol>
</li></ol>



  </li><li><a href="OTWP#wiki-1OTWPSimpleQueries">Simple Queries</a> <ol><li>PUT /_api/simple/all </li><li><a href="OTWP#wiki-1OTWPSimpleQueriesByExample">PUT /_api/simple/by-example</a> </li><li><a href="OTWP#wiki-1OTWPSimpleQueriesNear">PUT /_api/simple/near</a> </li><li><a href="OTWP#wiki-1OTWPSimpleQueriesWithin">PUT /_api/simple/within</a> </li></ol>
</li><li><a href="Key-Value">REST Interface for storing key-value pairs</a> <ol><li><a href="Key-Value#wiki-1Key-ValuePost">POST /_api/key/<em>collection-name</em>/<em>key</em></a> </li><li><a href="Key-Value#wiki-1Key-ValuePut">PUT /_api/key/<em>collection-name</em>/<em>key</em></a> </li><li><a href="Key-Value#wiki-1Key-ValueGet">GET /_api/key/<em>collection-name</em>/<em>key</em></a> </li><li><a href="Key-Value#wiki-1Key-ValueDelete">DELETE /_api/key/<em>collection-name</em>/<em>key</em></a> </li><li><a href="Key-Value#wiki-1Key-ValueSearch">GET /_api/keys/<em>collection-name</em>/<em>prefix</em></a> </li></ol>
</li></ol>
</li></ol>



 <hr>



<a name="1OTWPSimpleQueries"></a>

## Simple Queries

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

The default will find at most 100 documents near a given coordinate. The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> field to select a particular index.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>latitude</tt>: The latitude of the coordinate.</li></ul>


<ul><li><tt>longitude</tt>: The longitude of the coordinate.</li></ul>


<ul><li><tt>distance</tt>: If given, the attribute key used to store the distance. (optional)</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. The <tt>skip</tt> is applied before the <tt>limit</tt> restriction. The default is 100. (optional)</li></ul>


<ul><li><tt>geo</tt>: If given, the identifier of the geo-index to use. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for Cursors</a> for details.

<b>Examples</b>



Without distance:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/near
    { "collection" : "11172897562", "latitude" : 0, "longitude" : 0, "skip" : 1, "limit" : 2 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "hasMore": false,
      "count": 5,
      "result": [
        {
          "_id": "11172897562/11178271514",
          "loc": [
            0,
            -10
          ],
          "_rev": 11178271514
        },
        {
          "_id": "11172897562/11177616154",
          "loc": [
            -10,
            0
          ],
          "_rev": 11177616154
        }
      ],
      "code": 201,
      "error": false
    }


With distance:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/near
    { "collection" : "11182465818", "latitude" : 0, "longitude" : 0, "limit" : 2, "distance" : "distance" }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "hasMore": false,
      "count": 5,
      "result": [
        {
          "distance": 0,
          "_id": "11182465818/11187905306",
          "loc": [
            0,
            0
          ],
          "_rev": 11187905306
        },
        {
          "distance": 1111949.26644559,
          "_id": "11182465818/11187839770",
          "loc": [
            0,
            -10
          ],
          "_rev": 11187839770
        }
      ],
      "code": 201,
      "error": false
    }
 


 <hr>



<a name="1OTWPSimpleQueriesWithin"></a>
<b>PUT /_api/simple/within</b>

This will find all documents with in a given radius around the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> field to select a particular index.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>latitude</tt>: The latitude of the coordinate.</li></ul>


<ul><li><tt>longitude</tt>: The longitude of the coordinate.</li></ul>


<ul><li><tt>radius</tt>: The maximal radius.</li></ul>


<ul><li><tt>distance</tt>: If given, the attribute key used to store the distance. (optional)</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li></ul>


<ul><li><tt>geo</tt>: If given, the identifier of the geo-index to use. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for Cursors</a> for details.

<b>Examples</b>



Without distance:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/within
    { "collection" : "2076584128", "latitude" : 0, "longitude" : 0, "skip" : 1, "radius" : 1111950 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        {
          "_id": "2076584128/2082744512",
          "loc": [ 10, 0 ],
          "_rev": 2082744512
        },
        {
          "_id": "2076584128/2082089152",
          "loc": [ 0, 10 ],
          "_rev": 2082089152
        },
        {
          "_id": "2076584128/2081302720",
          "loc": [ -10, 0 ],
          "_rev": 2081302720
        },
        {
          "_id": "2076584128/2081958080",
          "loc": [ 0, -10 ],
          "_rev": 2081958080
        }
      ],
      "code": 201,
      "hasMore": false,
      "count": 4,
      "error": false
    }


With distance:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/within
    { "collection" : "2086152384", "latitude" : 0, "longitude" : 0, "distance" : "distance", "radius" : 1111950 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        {
          "distance": 0,
          "_id": "2086152384/2091591872",
          "loc": [ 0, 0 ],
          "_rev": 2091591872
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2090870976",
          "loc": [ -10, 0 ],
          "_rev": 2090870976
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2091657408",
          "loc": [ 0, 10 ],
          "_rev": 2091657408
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2092312768",
          "loc": [ 10, 0 ],
          "_rev": 2092312768
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2091526336",
          "loc": [ 0, -10 ],
          "_rev": 2091526336
        }
      ],
      "code": 201,
      "hasMore": false,
      "count": 5,
      "error": false
    }
 


 <hr>

 


