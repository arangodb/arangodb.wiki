# HTTP Interface for Collections

This is an introduction to AvocadoDB's Http interface to documents.

<hr>

 <ol><li><a href="HttpCollection#wiki-1HttpCollectionIntro">Collections</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionResource">Address of an Collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionHttp">Working with Collections using HTTP</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/<var>collection-identifier</var></a> </li></ol>
</li></ol>



 <hr>



<a name="1HttpCollectionIntro"></a>

## Collections

<b>Collection</b>: A collection consists of documents. It is uniquely identified by it's collection identifier. It also has a unique name. 




<b>Collection Identifier</b>: A collection identifier identifies a collection in a database. It is an integer and is unique within the database. 




<b>Collection Name</b>: A collection name identifies a collection in a database. It is an string and is unique within the database. Unlike the collection identifier it is supplied by the creator of the collection. The collection name can consist of letter, digits and the characters <tt>_</tt> and <tt>-</tt>. However, the first character must be a letter. 




The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (POST, GET, PUT, DELETE).

<a name="1HttpCollectionResource"></a>

## Address of an Collection

All collections in AvocadoDB have an unique identifier. This collection identifier identifies a collection and is managed by AvocadoDB. All collections are found under the URI

<tt>[http://](http://)<em>server</em>:<em>port</em>/_api/collection/<em>collection-identifier</em></tt>

For example: Assume that the collection identifier is <tt>7254820</tt>, then the URL of that collection is:

<tt>[http://localhost:8529/_api/collection/7254820](http://localhost:8529/_api/collection/7254820)</tt>

<a name="1HttpCollectionHttp"></a>

## Working with Collections using HTTP

<a name="1HttpCollectionRead"></a>
<b>GET /_api/collection/<em>collection-identifier</em></b>

The result is an objects describing the collection with the following attributes:

<tt>id</tt>: The identifier of the collection.

<tt>name</tt>: The name of the collection.

<tt>waitForSync</tt>: If <tt>true</tt> then creating or changing a document will wait until the data has been synchronised to disk.

<tt>status</tt>: The status of the collection as number.

<ul><li>1: new born collection</li><li>2: unloaded</li><li>3: loaded</li><li>5: deleted</li><li>6: in the process of being unloaded</li></ul>


Every other status indicates a corrupted collection.

If the <em>collection-identifier</em> is missing, then a <tt>HTTP 400</tt> is returned. If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier. In this case the response will contain a field "Location" which contains the correct location.

<b>GET /_api/collection/<em>collection-identifier</em>/count</b>

In addition to the above, the result also contains the number of documents. Note that this will always load the collection into memory.

<tt>count</tt>: The number of documents inside the collection.

<b>GET /_api/collection/<em>collection-identifier</em>/figures</b>

In addition to the above, the result also contains the number of documents and additional statistical information about the collection. Note that this will always load the collection into memory.

<tt>count</tt>: The number of documents inside the collection.

<tt>figures.alive.count</tt>: The number of living documents.

<tt>figures.alive.size</tt>: The total size in bytes used by all living documents.

<tt>figures.dead.count</tt>: The number of dead documents.

<tt>figures.dead.size</tt>: The total size in bytes used by all dead documents.

<tt>figures.datafile.count</tt>: The number of active datafiles.

<tt>journalSize</tt>: The maximal size of the journal in bytes.

<b>Examples</b>



Using an identifier:

    > curl -X GET --dump - http://localhost:8529/_api/collection/73482
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "id": 73482,
      "status": 3,
      "error": false
    }


Using a name:

    > curl -X GET --dump - http://localhost:8529/_api/collection/UnitTestsCollectionBasics
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "id": 73482,
      "status": 3,
      "error": false
    }


Using an identifier and requesting the number of documents:

    > curl -X GET --dump - http://localhost:8529/_api/collection/73482/count
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482/count
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "id": 73482,
      "count": 0,
      "status": 3,
      "error": false
    }


Using an identifier and requesting the figures of the collection:

    > curl -X GET --dump - http://localhost:8529/_api/collection/73482/figures
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482/figures
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "figures": {
        "datafiles": {
          "count": 1
        },
        "alive": {
          "size": 0,
          "count": 0
        },
        "dead": {
          "size": 2384,
          "count": 149
        }
      },
      "waitForSync": true,
      "id": 73482,
      "journalSize": 134217728,
      "count": 0,
      "status": 3,
      "error": false
    }
 


 <hr>



<a name="1RestDocumentCreate"></a>
<b>POST /document?collection=<em>collection-identifier</em></b>

Creates a new document in the collection identified by the <em>collection-identifier</em>. A JSON representation of the document must be passed as the body of the POST request.

If the document was created successfully, then a <tt>HTTP 201</tt> is returned and the "Location" header contains the path to the newly created document. The "ETag" header field contains the revision of the document.

The body of the response contains a JSON object with the same information. The attribute <tt>_id</tt> contains the document handle of the newly created document, the attribute <tt>_rev</tt> contains the document revision.

If the collection parameter <tt>waitForSync</tt> is <tt>false</tt>, then a <tt>HTTP 202</tt> is returned in order to indicate that the document has been accepted but not yet stored.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

If the body does not contain a valid JSON representation of an document, then a <tt>HTTP 400</tt> is returned and the body of the response contains an error document.

<b>POST /document?collection=<em>collection-name</em>&createCollection=<em>create</em></b>

Instead of a <em>collection-identifier</em>, a <em>collection-name</em> can be used. If <em>createCollection</em> is true, then the collection is created if it does not exists.

<b>Examples</b>



Create a document given a collection identifier <tt>161039</tt> for the collection named <tt>demo</tt>. Note that the revision identifier might or might by equal to the last part of the document handle. It generally will be equal, but there is no guaranty.

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=73482
    { "Hallo" : "World" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /document/73482/26445614
    etag: "26445614"
    
    {
      "_rev": 26445614,
      "_id": "73482/26445614",
      "error": false
    }


Create a document in a collection where <tt>waitForSync</tt> is <tt>false</tt>.

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=2957066
    { "Hallo" : "World" }
    
    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    location: /document/2957066/26576686
    etag: "26576686"
    
    {
      "_rev": 26576686,
      "_id": "2957066/26576686",
      "error": false
    }


Create a document in a known, named collection

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=UnitTestsCollectionBasics
    { "Hallo" : "World" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /document/73482/26707758
    etag: "26707758"
    
    {
      "_rev": 26707758,
      "_id": "73482/26707758",
      "error": false
    }


Create a document in a new, named collection

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=UnitTestsCollectionNamed1332797687&createCollection=true
    { "Hallo" : "World" }
    
    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    location: /document/26838830/28280622
    etag: "28280622"
    
    {
      "_rev": 28280622,
      "_id": "26838830/28280622",
      "error": false
    }


Unknown collection identifier:

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=123456
    {}
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "collection /collection/123456 not found",
      "errorNum": 1203,
      "code": 404,
      "error": true
    }


Illegal document:

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=73482
    { 1 : 2 }
    
    HTTP/1.1 400 Bad Request
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "expecting attribute name",
      "errorNum": 600,
      "code": 400,
      "error": true
    }
 


 <hr>



<a name="1RestDocumentUpdate"></a>
<b>PUT /document/<em>document-handle</em></b>

Updates the document identified by <em>document-handle</em>. If the document exists and can be updated, then a <tt>HTTP 201</tt> is returned and the "ETag" header field contains the new revision of the document.

Note the updated document passed in the body of the request normally also contains the <em>document-handle</em> in the attribute <tt>_id</tt> and the revision in <tt>_rev</tt>. These attributes, however, are ignored. Only the URI and the "ETag" header are relevant in order to avoid confusion when using proxies.

The body of the response contains a JSON object with the information about the handle and the revision. The attribute <tt>_id</tt> contains the known <em>document-handle</em> of the updated document, the attribute <tt>_rev</tt> contains the new document revision.

If the document does not exists, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

If an etag is supplied in the "If-Match" header field, then the AvocadoDB checks that the revision of the document is equal to the etag. If there is a mismatch, then a <tt>HTTP 409</tt> conflict is returned and no update is performed.

<b>PUT /document/<em>document-handle</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is <tt>last</tt>, then the last write will win.

<b>PUT /document/<em>collection-identifier</em>/<em>document-identifier</em>?rev=<em>etag</em></b>

You can also supply the etag using the parameter <tt>rev</tt> instead of an "ETag" header. You must never supply both the "ETag" header and the <tt>rev</tt> parameter.

<b>Examples</b>



Using document handle:

    > curl --data @- -X PUT --dump - http://localhost:8529/document/73482/29853486
    { "World" : "Hallo" }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 29919022,
      "_id": "73482/29853486",
      "error": false
    }


Unknown document handle:

    > curl --data @- -X PUT --dump - http://localhost:8529/document/73482/234567
    {}
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "document /document/73482/234567 not found",
      "errorNum": 1202,
      "code": 404,
      "error": true
    }


Produce a revision conflict:

    > curl --data @- -X PUT \'-H if-match: "30050093"\' --dump - http://localhost:8529/document/73482/30050094
    { "World" : "Hallo" }
    
    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 30050094,
      "_id": "73482/30050094",
      "error": true
    }


Last write wins:

    > curl --data @- -X PUT \'-H if-match: "30246701"\' --dump - http://localhost:8529/document/73482/30246702?policy=last
    { "World" : "Hallo" }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 30312238,
      "_id": "73482/30246702",
      "error": false
    }


Alternative to header field:

    > curl --data @- -X PUT --dump - http://localhost:8529/document/73482/30443310?rev=30443309
    { "World" : "Hallo" }
    
    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 30443310,
      "_id": "73482/30443310",
      "error": true
    }
 


 <hr>



<a name="1RestDocumentDelete"></a>
<b>DELETE /document/<em>document-handle</em></b>

Deletes the document identified by <em>document-handle</em>. If the document exists and could be deleted, then a <tt>HTTP 204</tt> is returned.

The body of the response contains a JSON object with the information about the handle and the revision. The attribute <tt>_id</tt> contains the known <em>document-handle</em> of the updated document, the attribute <tt>_rev</tt> contains the known document revision.

If the document does not exists, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

If an etag is supplied in the "If-Match" field, then the AvocadoDB checks that the revision of the document is equal to the etag. If there is a mismatch, then a <tt>HTTP 412</tt> conflict is returned and no delete is performed.

<b>DELETE /document/<em>document-handle</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is <tt>last</tt>, then the last write will win.

<b>DELETE /document/<em>document-handle</em>?rev=<em>etag</em></b>

You can also supply the etag using the parameter <tt>rev</tt> instead of an "If-Match" header. You must never supply both the "If-Match" header and the <tt>rev</tt> parameter.

<b>Examples</b>



Using document handle:

    > curl -X DELETE --dump - http://localhost:8529/document/73482/30967598
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 30967598,
      "_id": "73482/30967598",
      "error": false
    }


Unknown document handle:

    > curl -X DELETE --dump - http://localhost:8529/document/73482/234567
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "document /document/73482/234567 not found",
      "errorNum": 1202,
      "code": 404,
      "error": true
    }


Revision conflict:

    > curl -X DELETE \'-H if-match: "31098669"\' --dump - http://localhost:8529/document/73482/31098670
    
    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 31098670,
      "_id": "73482/31098670",
      "error": true
    }
 


 <hr>



<a name="1RestDocumentHead"></a>
<b>HEAD /document/<em>document-handle</em></b>

Like <tt>GET</tt>, but only returns the header fields and not the body. You can use this call to get the current revision of a document or check if the document was deleted.

<b>Examples</b>



    > curl -X HEAD --dump - http://localhost:8529/document/73482/29591342
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: "29591342"
 


 <hr>



<a name="1RestDocumentReadAll"></a>
<b>GET /document?collection=<em>collection-identifier</em></b>

Returns a list of all URI for all documents from the collection identified by <em>collection-identifier</em>.

Instead of a <em>collection-identifier</em>, a collection name can be given.

<b>Examples</b>



    > curl -X GET --dump - http://localhost:8529/document?collection=6627082
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "documents": [
        "/document/6627082/29198126",
        "/document/6627082/29329198",
        "/document/6627082/29263662"
      ]
    }
 


 


