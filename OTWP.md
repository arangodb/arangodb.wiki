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



  </li><li><a href="HttpSimple">HTTP Interface for Simple Queries</a> <ol><li><a href="HttpSimple#wiki-1HttpSimpleIntro">Simple Queries</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleHttp">Working with Simples Queries using HTTP</a> <ol><li><a href="HttpSimple#wiki-1HttpSimpleAll">POST /_api/simple/all</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleByExample">POST /_api/simple/by-example</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleFirstExample">POST /_api/simple/first-example</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleNear">POST /_api/simple/near</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleWithin">POST /_api/simple/within</a> </li></ol>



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

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>example</tt>: The example.</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for Cursors</a> for details.

<b>Examples</b>



Matching an attribute:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/by-example
    { "collection" : "3179705695", "example" : [ { "i" : 1 } ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        { "a": { "k": 2, "j": 2 }, "i": 1, "_rev": 3181802847, "_id": "3179705695/3181802847" },
        { "a": { "j": 1 }, "i": 1, "_rev": 3181475167, "_id": "3179705695/3181475167" },
        { "a": { "k": 1, "j": 1 }, "i": 1, "_rev": 3181737311, "_id": "3179705695/3181737311" },
        { "i": 1, "_rev": 3181147487, "_id": "3179705695/3181147487" }
      ],
      "count": 4,
      "error": false,
      "hasMore": false,
      "code": 201
    }


Matching an attribute which is a sub-document:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/by-example
    { "collection" : "3179705695", "example" : [ { "a" : { "j" : 1 } } ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        { "a": { "j": 1 }, "i": 1, "_rev": 3181475167, "_id": "3179705695/3181475167" }
      ],
      "count": 1,
      "error": false,
      "hasMore": false,
      "code": 201
    }


Matching an attribute within a sub-document:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/by-example
    { "collection" : "3179705695", "example" : [ "a.j", 1 ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        { "a": { "j": 1 }, "i": 1, "_rev": 3181475167, "_id": "3179705695/3181475167" },
        { "a": { "k": 1, "j": 1 }, "i": 1, "_rev": 3181737311, "_id": "3179705695/3181737311" }
      ],
      "count": 2,
      "error": false,
      "hasMore": false,
      "code": 201
    }
 


 <hr>

 


