# REST Interface for Documents

The basic operations (create, read, update, delete) for documents are
mapped to the standard HTTP methods (POST, GET, PUT, DELETE). An
identifier for the revision is returned in the "ETag" field. If you
modify a document, you can use the "ETag" field to detect conflicts.

<hr>

<ol><li>
<a href="RestDocument#wiki-1RestCollectionCreate">POST
/collection/<cid></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionRead">GET
/collection/<cid>/<doc-ref></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionUpdate">PUT
/collection/<cid>/<doc-ref></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionDelete">DELETE
/collection/<cid>/<doc-ref></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionHead">HEAD
/collection/<cid>/<doc-ref></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionReadAll">GET
/collection/<cid></a>
</li></ol>



<hr>



<a name="1RestCollectionCreate"></a> <b>POST
/collection/<em>collection-identifier</em></b>

Creates a new document in the collection identified by the
<em>collection-identifier</em>. A JSON representation of the document
must be passed in the body of the POST request.

If the document was created, then a <tt>HTTP 201</tt> is returned and
the "Location" header contains the path to the newly created document.
The "ETag" contains the revision of the newly created document.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP
404</tt> is returned.

If the body does not contain a valid JSON representation of an document,
then a <tt>HTTP 400</tt> is returned.

<b>POST /collection/<em>collection-name</em></b>

Same as above. Instead of a collection identifier, a
<em>collection-name</em> can be given.

<b>Examples</b>

Create a document given a collection identifier:

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/collection/9496015
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13323664"
    location: /collection/9496015/13323664
    content-length: 0

Unknown collection identifier:

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/collection/9496016
    { "Hallo" : "World" }

    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 90

    { "error" : true, "message" : "collection /collection/9496016 not found", "code" : 404}

Illegal document:

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/collection/9496015
    { Hallo }

    HTTP/1.1 400 Bad Request
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 71

    { "error" : true, "message" : "expecting attribute name", "code" : 400}

Create a document given a collection name:

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/collection/examples
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13389200"
    location: /collection/9496015/13389200
    content-length: 0

<hr>



<a name="1RestCollectionRead"></a> reads a single document

<b>GET
/collection/<em>collection-identifier</em>/<em>document-identifier</em></b>

Returns the document identified by <em>document-identifier</em> from the
collection identified by <em>collection-identifier</em>.

If the document exists, then a <tt>HTTP 200</tt> is returned and the
JSON representation of the document is the body of the response.

If the collection identifier points to a non-existing collection, then a
<tt>HTTP 404</tt> is returned and the body contains an error document.

If the document identifier points to a non-existing document, then a
<tt>HTTP 404</tt> is returned and the body contains an error document.

<b>GET
/collection/<em>collection-identifier</em>/<em>document-reference</em></b>

Same as above. Instead of a document identifier, a
<em>document-reference</em> can be given.

<b>GET
/collection/<em>collection-name</em>/<em>document-identifier</em></b>

Same as above. Instead of a collection identifier, a
<em>collection-name</em> can be given.

<b>GET
/collection/<em>collection-name</em>/<em>document-reference</em></b>

Same as above with <em>collection-name</em> and
<em>document-reference</em>.

<b>Examples</b>

Use a collection and document identfier:

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/collection/examples
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658605"
    location: /collection/9496015/13658604
    content-length: 0

    > curl -X GET --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658605"
    content-length: 43

    { "Hallo" : "World",
      "_id" : "9496015:13658604",
      "_rev" : 13658605 }

Use a collection name and document reference:

    > curl -X GET --dump - http://localhost:8529/collection/example/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658605"
    content-length: 43

    { "Hallo" : "World",
      "_id" : "9496015:13658604",
      "_rev" : 13658605 }

Unknown document identifier:

    > curl --dump - http://localhost:8529/collection/145168/2176785
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 94

    { "error" : true, 
      "message" : "document /collection/145168/2176785 not found", 
      "code" : 404 }

Unknown collection identifier:

    > curl --dump - http://localhost:8529/collection/145169/2176785
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 94

    { "error" : true, 
      "message" : "collection /collection/145169 not found", 
      "code" : 404 }

<hr>



<b>GET /collection/<em>collection-identifier</em></b>

Returns all the URI for the document from the collection identified by
<em>collection-identifier</em>.

<b>GET /collection/<em>collection-name</em></b>

Same as above. Instead of a collection identifier, a
<em>collection-name</em> can be given.

<b>Examples</b>

    > curl -X GET --dump - http://localhost:8529/collection/9496015
    HTTP/1.1 200 OK
    connection: Keep-Alive
    content-type: application/json
    server: triagens GmbH High-Performance HTTP Server

    { "documents" : [
      "/collection/173560/1973117",
      "/collection/173560/1854703",
      "/collection/173560/1946150",
      "/collection/173560/2075398",
      "/collection/173560/1680888"
    ] }

<hr>



<a name="1RestCollectionUpdate"></a> <b>PUT
/collection/<em>collection-identifier</em>/<em>document-reference</em></b>

Updates the document referenced by <em>document-reference</em>. If the
document exists and could be updated, then a <tt>HTTP 201</tt> is
returned and the "ETag" header contains the new revision of the
document.

    > curl --data @- -X PUT --dump - http://localhost:8529/collection/9496015/9496015:13658604
    { "Hallo" : "You" }

    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 0

    > curl -X GET --dump - http://localhost:8529/collection/9496015/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 41

    { "Hallo" : "You", 
      "_id" : "9496015:13658604",
      "_rev" : 13865832 }

If the document does not exists, then a <tt>HTTP 404</tt> is returned.

    > curl --data @- -X PUT --dump - http://localhost:8529/collection/9496015/9496015:13658605
    {}

    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 95

    { "error" : true, 
      "message" : "document /collection/9496015/9496015:13658605 not found",
      "code" : 404 }

If an etag is supplied in the "ETag" field, then the AvocadoDB checks
that the revision of the document is equal to the etag. If there is a
mismatch, then a <tt>HTTP 409</tt> conflict is returned and no update is
performed.

    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 41

    {"Hallo":"You","_id":"9496015:13658604"}

    >curl --data @- -X PUT --header \'etag: "13865832"\' --dump - http://localhost:8529/_document/9496015:13658604
    { "Hallo" : "World" }

    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14252313"
    content-length: 0

    > curl --data @- -X PUT --header \'etag: "13865832"\' --dump - http://localhost:8529/_document/9496015:13658604
    { "Hallo" : "World" }

    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 101

    { "error" : true, "message" : "document /_document/9496015:13658604 is been altered", "code" : 409}

<b>PUT
/collection/<em>collection-identifier</em>/<em>document-reference</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is
<tt>last</tt>, then the last write will win.

    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14252313"
    content-length: 43

    > curl --data @- -X PUT --header \'etag: "13865833"\' --dump - http://localhost:8529/_document/9496015:13658604
    { "Hallo" : "Me" }

    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 101

    { "error" : true, "message" : "document /_document/9496015:13658604 is been altered", "code" : 409}

    > curl --data @- -X PUT --header \'etag: "13865833"\' --dump - http://localhost:8529/_document/9496015:13658604?policy=last
    { "Hallo" : "Me" }

    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14384917"
    content-length: 0

<b>PUT
/collection/<em>collection-identifier</em>/<em>document-reference</em>?\_rev=<em>etag</em></b>

You can also supply the etag using the parameter "\_rev" instead of an
"ETag" header.

    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14755542"
    content-length: 27

    {,"_id":"9496015:13658604"}

    > curl --data @- -X PUT --dump - http://localhost:8529/_document/9496015:13658604?_rev=1234567
    {}

    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 101

    { "error" : true, "message" : "document /_document/9496015:13658604 is been altered", "code" : 409}

<hr>



<a name="1RestCollectionDelete"></a> <b>DELETE
/_document/<em>document-reference</em></b>

Deletes the document referenced by <em>document-reference</em>. If the
document exists and could be deleted, then a <tt>HTTP 204</tt> is
returned.

    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14755542"
    content-length: 27

    {"_id":"9496015:13658604"}

    > curl -X DELETE --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 0

If the document does not exists, then a <tt>HTTP 404</tt> is returned.

    > curl -X DELETE --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 95

    { "error" : true, "message" : "document /_document/9496015:13658604 not found", "code" : 404}

If an etag is supplied in the "ETag" field, then the AvocadoDB checks
that the revision of the document is equal to the etag. If there is a
mismatch, then a <tt>HTTP 409</tt> conflict is returned and no delete is
performed.

    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14755542"
    content-length: 27

    {,"_id":"9496015:13658604"}

    > curl -X DELETE --header \'etag: "13865833"\' --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 101

    { "error" : true, "message" : "document /_document/9496015:13658604 is been altered", "code" : 409}

<b>DELETE
/_document/<em>document-reference</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is
<tt>last</tt>, then the last write will win.

<b>DELETE /_document/<em>document-reference</em>?
\_rev=<em>etag</em></b>

You can also supply the etag using the parameter "\_rev" instead of an
"ETag" header.

<hr>



<a name="1RestCollectionHead"></a> reads a single document head

<b>HEAD
/collection/<em>collection-identifier</em>/<em>document-identifier</em></b>

<b>HEAD
/collection/<em>collection-identifier</em>/<em>document-reference</em></b>

<b>HEAD
/collection/<em>collection-name</em>/<em>document-identifier</em></b>

<b>HEAD
/collection/<em>collection-name</em>/<em>document-reference</em></b>

Like <tt>GET</tt>, but does not return the body.

<b>Examples</b>

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/collection/examples
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658605"
    location: /collection/9496015/13658604
    content-length: 0

    > curl -X HEAD --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658605"
    content-length: 0

<hr>



<a name="1RestCollectionReadAll"></a> <b>GET
/collection/<em>collection-identifier</em></b>

Returns all the URI for the document from the collection identified by
<em>collection-identifier</em>.

<b>GET /collection/<em>collection-name</em></b>

Same as above. Instead of a collection identifier, a
<em>collection-name</em> can be given.

<b>Examples</b>

    > curl -X GET --dump - http://localhost:8529/collection/9496015
    HTTP/1.1 200 OK
    connection: Keep-Alive
    content-type: application/json
    server: triagens GmbH High-Performance HTTP Server

    { "documents" : [
      "/collection/173560/1973117",
      "/collection/173560/1854703",
      "/collection/173560/1946150",
      "/collection/173560/2075398",
      "/collection/173560/1680888"
    ] }
