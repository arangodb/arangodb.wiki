# REST Interface for Documents

This is an introduction to AvocadoDB's REST interface to documents.

<hr>

<ol><li>
<a href="RestDocument#wiki-1RestDocumentIntro">Documents, Identifiers,
Handles</a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentResource">Address and ETag of an
Document</a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentHttp">Working with Documents
using REST</a>
<ol><li>
<a href="RestDocument#wiki-1RestDocumentRead">GET
/document/<var>document-handle</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentCreate">POST
/document/collection=<var>collection-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentUpdate">PUT
/document/<var>document-handle</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentDelete">DELETE
/document/<var>document-handle</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentHead">HEAD
/document/<var>document-handle</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentReadAll">GET
/document/collection=<var>collection-identifier</var></a>
</li></ol>
</li></ol>



<hr>



<a name="1RestDocumentIntro"></a>
## Documents, Identifiers, Handles

<b>Document</b>: Documents in AvocadoDB are JSON objects. These objects
can be nested (to any depth) and may contains lists.

For example:

    {
      "_id" : "1234567/2345678",
      "_rev" : "3456789",
      "firstName" : "Hugo",
      "lastName" : "Schlonz",
      "address" : {
        "street" : "Strasse 1",
        "city" : "Hier"
      },
      "hobbies" : [
        "swimming",
        "biking",
        "programming"
      ]
    }

All documents contain two special fields, the document handle in
<tt>_id</tt> and the etag aka document revision in <tt>_rev</tt>.

All examples in the document assume that you have created some example
collections, see <a href="ExamplesSetup">Preparing the Examples</a>.

<b>Document Handle</b>: A document handle uniquely identifies a document
in the database. It is a string and consists of a collection identifier
and a document identifier separated by <tt>/</tt>.

<b>Document Identifier</b>: A document identifier identifies a document
in a given collection. It is an integer and is unique within the
collection of the document.

<b>Document Revision</b>: As AvocaodDB supports MVCC, documents can
exist in more than one revision. The document revision is the MVCC token
used to identify a particular revision of a document. It is an integer
and unique within the list of document revision for a single document.
Earlier revision of a document have smaller numbers. In order to find a
particular revision of a document, you need the document handle and the
document revision.

<b>Document Etag</b>: The document revision enclosed in double quotes.

The basic operations (create, read, update, delete) for documents are
mapped to the standard HTTP methods (POST, GET, PUT, DELETE). An
identifier for the document revision is returned in the "ETag" header
field. If you modify a document, you can use the "If-Match" field to
detect conflicts. The revision of a document can be checking using the
HTTP method HEAD.

<a name="1RestDocumentResource"></a>
## Address and ETag of an Document

All documents in AvocadoDB have a document handle. This handle uniquely
defines a document and is managed by AvocadoDB. Assume that the document
handle, which is stored in the <tt>\_id</tt> field of the document, is
<tt>7254820/362549736</tt>, then the HTTP URI of that document is:

<tt>[http://localhost:8529/document/7254820/362549736](http://localhost:8529/document/7254820/362549736)</tt>

Each document also has a document revision or etag with is returned in
the "ETag" header field when requesting a document.

If you obtain a document using <tt>GET</tt> and you want to check if a
newer revision is available, then you can use the "If-None-Match"
header. If the document is unchanged, a <tt>HTTP 412</tt> is returned.

If you want to update or delete a document, then you can use the
"If-Match" header. If the document has changed, then the operation is
aborted and a <tt>HTTP 409</tt> is returned.

<a name="1RestDocumentHttp"></a>
## Working with Documents using REST

<a name="1RestDocumentRead"></a> <b>GET
/document/<em>document-handle</em></b>

Returns the document identified by <em>document-handle</em>. The
returned document contains two special attributes: <tt>_id</tt>
containing the document handle and <tt>_rev</tt> containing the
revision.

If the document exists, then a <tt>HTTP 200</tt> is returned and the
JSON representation of the document is the body of the response.

If the <em>document-handle</em> points to a non-existing document, then
a <tt>HTTP 404</tt> is returned and the body contains an error document.

<b>Examples</b>

Use a collection and document identfier:

    > curl -X GET --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658605"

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

    { "Hallo" : "World",
      "_id" : "9496015:13658604",
      "_rev" : 13658605 }

Unknown document identifier:

    > curl --dump - http://localhost:8529/collection/145168/2176785
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true, 
      "message" : "document /collection/145168/2176785 not found", 
      "code" : 404 }

Unknown collection identifier:

    > curl --dump - http://localhost:8529/collection/145169/2176785
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true, 
      "message" : "collection /collection/145169 not found", 
      "code" : 404 }

<hr>



<a name="1RestDocumentCreate"></a> <b>POST
/document?collection=<em>collection-identifier</em></b>

Creates a new document in the collection identified by the
<em>collection-identifier</em>. A JSON representation of the document
must be passed as the body of the POST request.

If the document was created successfully, then a <tt>HTTP 201</tt> is
returned and the "Location" header contains the path to the newly
created document. The "ETag" header field contains the revision of the
document.

The body of the response contains a JSON object with the same
information. The attribute <tt>_id</tt> contains the document handle of
the newly created document, the attribute <tt>_rev</tt> contains the
document revision.

If the collection parameter <tt>waitForSync</tt> is <tt>false</tt>, then
a <tt>HTTP 202</tt> is returned in order to indicate that the document
has been accepted but not yet stored.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP
404</tt> is returned and the body of the response contains an error
document.

If the body does not contain a valid JSON representation of an document,
then a <tt>HTTP 400</tt> is returned and the body of the response
contains an error document.

<b>POST
/document?collection=<em>collection-identifier</em>&createCollection=<em>create</em></b>

Instead of a <em>collection-identifier</em>, a collection name can be
used. If <em>create</em> is true, then the collection is created if it
does not exists.

<b>Examples</b>

Create a document given a collection identifier <tt>161039</tt> for the
collection named <tt>demo</tt>. Note that the revision identifier might
or might by equal to the last part of the document handle. It generally
will be equal, but there is no guaranty.

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=161039
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /document/161039/2686242
    etag: "2686242"

    {
      "_rev": 2686242,
      "_id": "161039/2686242",
      "error": false
    }

Create a document in collection where <tt>waitForSync</tt> is
<tt>false</tt>.

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=164100
    { "Hallo" : "World" }

    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    location: /document/164100/2982148
    etag: "2982148"

    {
      "_rev": 2982148,
      "_id": "164100/2982148",
      "error": false
    }

Create a document in a known, named collection

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=demo
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /document/161039/3965188
    etag: "3965188"

    {
      "_rev": 3965188,
      "_id": "161039/3965188",
      "error": false
    }

Create a document in a new, named collection

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=NewCollection&create=true
    { "Hallo" : "World" }

    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    location: /document/33652169/35159497
    etag: "35159497"

    {
      "_rev": 35159497,
      "_id": "33652169/35159497",
      "error": false
    }

Unknown collection identifier:

    > curl -X POST --dump - http://localhost:8529/document?collection=123456

    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8

    {
      "errorMessage": "collection /collection/123456 not found",
      "errorNum": 1201,
      "code": 404,
      "error": true
    }

Illegal document:

    > curl --data @- -X POST --dump - http://localhost:8529/document?collection=173347
    { 1 : 2 }

    HTTP/1.1 400 Bad Request
    content-type: application/json; charset=utf-8

    {
      "errorMessage": "expecting attribute name",
      "errorNum": 502,
      "code": 400,
      "error": true
    }

<hr>



<a name="1RestDocumentUpdate"></a> <b>PUT
/document/<em>document-handle</em></b>

Updates the document identified by <em>document-handle</em>. If the
document exists and can be updated, then a <tt>HTTP 201</tt> is returned
and the "ETag" header field contains the new revision of the document.

Note the updated document passed in the body of the request normally
also contains the <em>document-handle</em> in the attribute <tt>_id</tt>
and the revision in <tt>_rev</tt>. These attributes, however, are
ignored. Only the URI and the "ETag" header are relevant in order to
avoid confusion when using proxies.

The body of the response contains a JSON object with the information
about the handle and the revision. The attribute <tt>_id</tt> contains
the known <em>document-handle</em> of the updated document, the
attribute <tt>_rev</tt> contains the new document revision.

If the document does not exists, then a <tt>HTTP 404</tt> is returned
and the body of the response contains an error document.

If an etag is supplied in the "If-Match" header field, then the
AvocadoDB checks that the revision of the document is equal to the etag.
If there is a mismatch, then a <tt>HTTP 409</tt> conflict is returned
and no update is performed.

<b>PUT /document/<em>document-handle</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is
<tt>last</tt>, then the last write will win.

<b>PUT
/document/<em>collection-identifier</em>/<em>document-identifier</em>?rev=<em>etag</em></b>

You can also supply the etag using the parameter <tt>rev</tt> instead of
an "ETag" header. You must never supply both the "ETag" header and the
<tt>rev</tt> parameter.

<b>Examples</b>

Using collection and document identifier:

    > curl --data @- -X PUT --dump - http://localhost:8529/collection/9496015/13658604
    { "Hallo" : "You" }

    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 0

    > curl -X GET --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"

    { "Hallo" : "You", 
      "_id" : "9496015:13658604",
      "_rev" : 13865832 }

Unknown document identifier:

    > curl --data @- -X PUT --dump - http://localhost:8529/collection/9496015/13658605
    {}

    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 95

    { "error" : true, 
      "message" : "document /collection/9496015/13658605 not found",
      "code" : 404 }

Produce a revision conflict:

    > curl -X GET --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"

    { "Hallo" : "You",
      "_id" : "9496015:13658604"
      "_rev" : 13865832 }

    > curl --data @- -X PUT --header \'etag: "13865832"\'
    >                       --dump - http://localhost:8529/collection/9496015/13658604
    { "Hallo" : "World" }

    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14252313"
    content-length: 0

    > curl --data @- -X PUT --header \'etag: "13865832"\'
    >                       --dump - http://localhost:8529/_document/9496015/13658604
    { "Hallo" : "World" }

    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true,
      "message" : "document /collection/9496015/13658604 has been altered",
      "code" : 409 }

Last write wins:

    > curl --data @- -X PUT --header \'etag: "13865833"\'
    >      --dump - http://localhost:8529/collection/9496015/13658604
    { "Hallo" : "Me" }

    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true,
      "message" : "document /collection/9496015:13658604 has been altered",
      "code" : 409}

    > curl --data @- -X PUT --header \'etag: "13865833"\'
    >      --dump - http://localhost:8529/collection/9496015:13658604?policy=last
    { "Hallo" : "Me" }

    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14384917"
    content-length: 0

Alternative to ETag header field:

    > curl --data @- -X PUT
    >      --dump - http://localhost:8529/collection/9496015:13658604?_rev=1234567
    {}

    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true, 
      "message" : "document /collection/9496015/13658604 is been altered",
      "code" : 409 }

<hr>



<a name="1RestDocumentDelete"></a> <b>DELETE
/document/<em>document-handle</em></b>

Deletes the document identified by <em>document-handle</em> from the
collection identified by <em>collection-identifier</em>. If the document
exists and could be deleted, then a <tt>HTTP 204</tt> is returned.

The body of the response contains a JSON object with the information
about the handle and the revision. The attribute <tt>_id</tt> contains
the known <em>document-handle</em> of the updated document, the
attribute <tt>_rev</tt> contains the known document revision.

If the document does not exists, then a <tt>HTTP 404</tt> is returned
and the body of the response contains an error document.

If an etag is supplied in the "If-Match" field, then the AvocadoDB
checks that the revision of the document is equal to the tag. If there
is a mismatch, then a <tt>HTTP 409</tt> conflict is returned and no
delete is performed.

<b>DELETE /document/<em>document-handle</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is
<tt>last</tt>, then the last write will win.

<b>DELETE /document/<em>document-handle</em>?rev=<em>etag</em></b>

You can also supply the etag using the parameter <tt>rev</tt> instead of
an "ETag" header. You must never supply both the "ETag" header and the
<tt>rev</tt> parameter.

<b>Examples</b>

Using collection and document identifier:

    > curl -X DELETE --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 0

Unknown document identifier:

    > curl -X DELETE --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true,
      "message" : "document /collection/9496015/13658604 not found", 
      "code" : 404 }

Revision conflict:

    > curl -X DELETE --header \'etag: "13865833"\'
    >                --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true,
      "message" : "document /collection/9496015/13658604 has been altered", 
      "code" : 409 }

<hr>



<a name="1RestDocumentHead"></a> <b>HEAD
/document/<em>document-handle</em></b>

Like <tt>GET</tt>, but only returns the header fields and not the body.
You can use this call to get the current revision of a document or check
if the document was deleted.

<b>Examples</b>

    > curl -X HEAD --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658605"
    content-length: 0

<hr>



<a name="1RestDocumentReadAll"></a> <b>GET
/document?collection=<em>collection-identifier</em></b>

Returns a list of all URI for all documents from the collection
identified by <em>collection-identifier</em>.

Instead of a <em>collection-identifier</em>, a collection name can be
given.

<b>Examples</b>

    > curl -X GET --dump - http://localhost:8529/collection/173560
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
      ]
    }
