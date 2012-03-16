# REST Interface for Documents

This is an introduction to AvocadoDB's REST interface to documents.

<hr>

<ol><li>
<a href="RestDocument#wiki-1RestDocumentIntro">Documents, Identifiers,
Handles</a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentResource">Address of an
Document</a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentHttp">Working with Documents
using REST</a>
<ol><li>
<a href="RestDocument#wiki-1RestDocumentCreate">POST
/collection/<var>collection-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentRead">GET
/collection/<var>collection-identifier</var>/<var>document-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentReadAll">GET
/collection/<var>collection-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentUpdate">PUT
/collection/<var>collection-identifier</var>/<var>document-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentDelete">DELETE
/collection/<var>collection-identifier</var>/<var>document-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestDocumentHead">HEAD
/collection/<var>collection-identifier</var>/<var>document-identifier</var></a>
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

All examples in the document assume that you have created some examples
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
identifier for the document revision is returned in the "ETag" field. If
you modify a document, you can use the "ETag" field to detect conflicts.
The revision of a document can be checking using the HTTP method HEAD.

<a name="1RestDocumentResource"></a>
## Address of an Document

All documents in AvocadoDB have a document handle. This handle uniquely
defines a document and is managed by AvocadoDB. Assume that the document
handle is <tt>7254820/362549736</tt>, then the HTTP URI of that
document, which is stored in the <tt>\_id</tt> field of the document,
is:

<tt>[http://localhost:8529/document/7254820/362549736](http://localhost:8529/document/7254820/362549736)</tt>

<a name="1RestDocumentHttp"></a>
## Working with Documents using REST

<a name="1RestDocumentRead"></a> <b>GET
/collection/<em>collection-identifier</em>/<em>document-identifier</em></b>

Returns the document identified by <em>document-identifier</em> from the
collection identified by <em>collection-identifier</em>.

If the document exists, then a <tt>HTTP 200</tt> is returned and the
JSON representation of the document is the body of the response.

If the collection identifier points to a non-existing collection, then a
<tt>HTTP 404</tt> is returned and the body contains an error document.

If the document identifier points to a non-existing document, then a
<tt>HTTP 404</tt> is returned and the body contains an error document.

Instead of a <em>document-identifier</em>, a document reference can be
given. A <tt>HTTP 400</tt> is returned, if there is a mismatch between
the <em>collection-identifier</em> and the <em>document-reference</em>.

Instead of a <em>collection-identifier</em>, a collection name can be
given.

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
/collection/<em>collection-identifier</em></b>

Creates a new document in the collection identified by the
<em>collection-identifier</em>. A JSON representation of the document
must be passed as the body of the POST request.

If the document was created successfully, then a <tt>HTTP 201</tt> is
returned and the "Location" header contains the path to the newly
created document. The "ETag" header field contains the revision of the
newly created document.

If the collection parameter <tt>waitForSync</tt> is <tt>false</tt>, then
a <tt>HTTP 202</tt> is returned in order to indicate that the document
has been accepted but not yet stored.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP
404</tt> is returned.

If the body does not contain a valid JSON representation of an document,
then a <tt>HTTP 400</tt> is returned.

Instead of a <em>collection-identifier</em>, a collection name can be
given.

<b>Examples</b>

Create a document given a collection identifier:

    > curl --data @- -X POST --dump - http://localhost:8529/collection/9496015
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13323664"
    location: /collection/9496015/13323664
    content-length: 0

Unknown collection identifier:

    > curl --data @- -X POST --dump - http://localhost:8529/collection/9496016
    { "Hallo" : "World" }

    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true, 
      "message" : "collection /collection/9496016 not found",
      "code" : 404}

Illegal document:

    > curl --data @- -X POST --dump - http://localhost:8529/collection/9496015
    { Hallo }

    HTTP/1.1 400 Bad Request
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server

    { "error" : true,
      "message" : "expecting attribute name", 
      "code" : 400}

Create a document given a collection name:

    > curl --data @- -X POST --dump - http://localhost:8529/collection/examples
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13389200"
    location: /collection/9496015/13389200
    content-length: 0

<hr>



<a name="1RestDocumentReadAll"></a> <b>GET
/collection/<em>collection-identifier</em></b>

Returns the URI for all documents from the collection identified by
<em>collection-identifier</em>.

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

<hr>



<a name="1RestDocumentUpdate"></a> <b>PUT
/collection/<em>collection-identifier</em>/<em>document-identifier</em></b>

Updates the document identified by <em>document-identifier</em> in the
collection identified by <em>collection-identifier</em>. If the document
exists and could be updated, then a <tt>HTTP 201</tt> is returned and
the "ETag" header field contains the new revision of the document.

If the document does not exists, then a <tt>HTTP 404</tt> is returned.

If an etag is supplied in the "ETag" field, then the AvocadoDB checks
that the revision of the document is equal to the etag. If there is a
mismatch, then a <tt>HTTP 409</tt> conflict is returned and no update is
performed.

Instead of a <em>document-identifier</em>, a document reference can be
given.

Instead of a <em>collection-identifier</em>, a collection name can be
given.

<b>PUT
/collection/<em>collection-identifier</em>/<em>document-identifier</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is
<tt>last</tt>, then the last write will win.

<b>PUT
/collection/<em>collection-identifier</em>/<em>document-identifier</em>?\_rev=<em>etag</em></b>

You can also supply the etag using the parameter "\_rev" instead of an
"ETag" header.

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
/collection/<em>collection-identifier</em>/<em>document-identifier</em></b>

Deletes the document identified by <em>document-identifier</em> from the
collection identified by <em>collection-identifier</em>. If the document
exists and could be deleted, then a <tt>HTTP 204</tt> is returned.

If the document does not exists, then a <tt>HTTP 404</tt> is returned.

If an etag is supplied in the "ETag" field, then the AvocadoDB checks
that the revision of the document is equal to the etag. If there is a
mismatch, then a <tt>HTTP 409</tt> conflict is returned and no delete is
performed.

Instead of a <em>document-identifier</em>, a document reference can be
given.

Instead of a <em>collection-identifier</em>, a collection name can be
given.

<b>DELETE
/collection/<em>collection-identifier</em>/<em>document-identifier</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is
<tt>last</tt>, then the last write will win.

<b>DELETE
/collection/<em>collection-identifier</em>/<em>document-identifier</em>?
\_rev=<em>etag</em></b>

You can also supply the etag using the parameter "\_rev" instead of an
"ETag" header.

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
/collection/<em>collection-identifier</em>/<em>document-identifier</em></b>

Like <tt>GET</tt>, but does not return the body.

<b>Examples</b>

    > curl -X HEAD --dump - http://localhost:8529/collection/9496015/13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658605"
    content-length: 0
