# Lightweight HTTP Interface

The AvocadoDB has a REST interface for accessing the resources. It
provides a lightweight HTTP interface to execute actions. Actions are
small JavaScript functions which encapsulate business logic.

Next steps:

-   learn more about [actions](Actions)

## REST Interface

Each resource has an identifier, which allows to access the given
resource.

-   collection: A collection can be referenced using the collection
    identifier or the collection name.
-   document: A document can be referenced using the collection
    identifier and the document identifier. Alternativly you can use a
    document reference which is a string of the form
    "collection-identifier:document-identifier".
-   index: An index can be referenced using the index identifier.
-   revision: Each document has a unique document identifier. However,
    it is possible to update documents. In this case the document
    identifier stays the same. Each new revision of such a document gets
    a new revision number.
-   etag: A revision of a document has an etag.

### CRUD for Documents

The basic operations (create, read, update, delete) for documents are
mapped to the standard HTTP methods (POST, GET, PUT, DELETE). An
identifier for the revision is returned in the "ETag" field. If you
modify a document, you can use the "ETag" field to detect conflicts.

<b>`POST /_document/<em>collection-identifier</em>`</b>

Creates a new document in the collection identified by the
<em>collection-identifier</em>. A JSON representation of the document
must be passed in the body of the POST request. If the document was
created, then a HTTP 201 is returned and the "Location" header contains
the path to the newly created document. The "ETag" contains the revision
of the newly created document.

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/9496015
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13323664"
    location: /_document/9496015:13323664
    content-length: 0

If the <em>collection-identifier</em> is unknown, then a HTTP 404 is
returned.

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/9496016
    { "Hallo" : "World" }

    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 90

    { "error" : true, "message" : "collection /_collection/9496016 not found", "code" : 404}

If the body does not contain a valid JSON representation of an document,
then a HTTP 400 is returned.

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/9496015
    { Hallo }

    HTTP/1.1 400 Bad Request
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 71

    { "error" : true, "message" : "expecting attribute name", "code" : 400}

<b>`POST /_document/<em>collection-name</em>`</b>

Creates a new document in the collection named <em>collection-name</em>.

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/examples
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13389200"
    location: /_document/9496015:13389200
    content-length: 0

<b>`GET /_document/<em>document-reference</em>`</b>

Returns the document referenced by <em>document-reference</em>. If the
document exists, then a HTTP 200 is returned and the JSON representation
of the document is the body of the response.

    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/examples
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658604"
    location: /_document/9496015:13658604
    content-length: 0

    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658604"
    content-length: 43

    {"Hallo":"World","_id":"9496015:13658604"}

If the document-reference points to a non-existing document, then a HTTP
404 is returned and the body contains an error document.

    > curl --dump - http://localhost:8529/_document/145168:2176785
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 94

    { "error" : true, "message" : "document /_document/145168:2176785 not found", "code" : 404}

<b>`PUT /_document/<em>document-reference</em>`</b>

Updates the document referenced by <em>document-reference</em>. If the
document exists and could be updated, then a HTTP 201 is returned and
the "ETag" header contains the new revision of the document.

    > curl --data @- -X PUT --dump - http://localhost:8529/_document/9496015:13658604
    { "Hallo" : "You" }

    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 0

    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 41

    {"Hallo":"You","_id":"9496015:13658604"}

If the document does not exists, then a HTTP 404 is returned.

    > curl --data @- -X PUT --dump - http://localhost:8529/_document/9496015:13658605
    {}

    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 95

    { "error" : true, "message" : "document /_document/9496015:13658605 not found", "code" : 404}

If an etag is supplied in the "ETag" field, then the AvocadoDB checks
that the revision of the document is equal to the etag. If there is a
mismatch, then a HTTP 409 conflict is returned and no update is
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

<b>`PUT /_document/<em>document-reference</em>?policy=<em>policy</em>`</b>

As before, if <em>policy</em> is `error`. If <em>pocily</em> is `last`,
then the last write will win.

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

<b>`PUT /_document/<em>document-reference</em>?_rev=<em>etag</em>`</b>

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

<b>`DELETE /_document/<em>document-reference</em>`</b>

Deletes the document referenced by <em>document-reference</em>. If the
document exists and could be deleted, then a HTTP 204 is returned.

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

If the document does not exists, then a HTTP 404 is returned.

    > curl -X DELETE --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 95

    { "error" : true, "message" : "document /_document/9496015:13658604 not found", "code" : 404}

If an etag is supplied in the "ETag" field, then the AvocadoDB checks
that the revision of the document is equal to the etag. If there is a
mismatch, then a HTTP 409 conflict is returned and no delete is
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

<b>`DELETE /_document/<em>document-reference</em>?policy=<em>policy</em>`</b>

As before, if <em>policy</em> is `error`. If <em>pocily</em> is `last`,
then the last write will win.

<b>`DELETE /_document/<em>document-reference</em>?_rev=<em>etag</em>`</b>

You can also supply the etag using the parameter "\_rev" instead of an
"ETag" header.
