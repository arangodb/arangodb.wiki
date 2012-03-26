# REST Interface for Documents

This is an introduction to AvocadoDB's REST interface for documents.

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
/document?collection=<var>collection-identifier</var></a>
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
/document?collection=<var>collection-identifier</var></a>
</li></ol>
</li></ol>



<hr>



<a name="1RestDocumentIntro"></a>
## Documents, Identifiers, Handles

<b>Document</b>: Documents in AvocadoDB are JSON objects. These objects
can be nested (to any depth) and may contains lists. Each document is
unique identified by its document handle.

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

All examples in the manual assume that you have created some example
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
defines a document and is managed by AvocadoDB. All documents are found
under the URI

<tt>[http://](http://)<em>server</em>:<em>port</em>/document/<em>document-handle</em></tt>

For exmaple: Assume that the document handle, which is stored in the
<tt>\_id</tt> field of the document, is <tt>7254820/362549736</tt>, then
the URL of that document is:

<tt>[http://localhost:8529/document/7254820/362549736](http://localhost:8529/document/7254820/362549736)</tt>

Each document also has a document revision or etag with is returned in
the "ETag" header field when requesting a document.

If you obtain a document using <tt>GET</tt> and you want to check if a
newer revision is available, then you can use the "If-None-Match"
header. If the document is unchanged, a <tt>HTTP 412</tt> is returned.

If you want to update or delete a document, then you can use the
"If-Match" header. If the document has changed, then the operation is
aborted and a <tt>HTTP 412</tt> is returned.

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

If the "If-None-Match" header is given, then it must contain exactly one
etag. The document is returned, if it has a different revision than the
given etag. Otherwise a <tt>HTTP 304</tt> is returned.

If the "If-Match" header is given, then it must contain exactly one
etag. The document is returned, if it has the same revision ad the given
etag. Otherwise a <tt>HTTP 412</tt> is returned.

<b>Examples</b>

Use a document handle:

    > curl -X GET  --dump - http://localhost:8529/document/73482/23236845

    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: "23236845"

    {
      "_rev": 23236845,
      "_id": "73482/23236845",
      "Hallo": "World"
    }

Use a document handle and an etag:

    > curl -X GET \'-H if-none-match: "23367917"\' --dump - http://localhost:8529/document/73482/23367917

    HTTP/1.1 304 Not Modified
    content-type: text/plain;charset=utf-8
    etag: "23367917"

Unknown document handle:

    > curl -X GET  --dump - http://localhost:8529/document/73482/234567

    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8

    {
      "errorMessage": "document /document/73482/234567 not found",
      "errorNum": 1202,
      "code": 404,
      "error": true
    }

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
/document?collection=<em>collection-name</em>&createCollection=<em>create</em></b>

Instead of a <em>collection-identifier</em>, a <em>collection-name</em>
can be used. If <em>createCollection</em> is true, then the collection
is created if it does not exists.

<b>Examples</b>

Create a document given a collection identifier <tt>161039</tt> for the
collection named <tt>demo</tt>. Note that the revision identifier might
or might by equal to the last part of the document handle. It generally
will be equal, but there is no guaranty.

    > curl --data @- -X POST  --dump - http://localhost:8529/document?collection=73482
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /document/73482/21270765
    etag: "21270765"

    {
      "_rev": 21270765,
      "_id": "73482/21270765",
      "error": false
    }

Create a document in a collection where <tt>waitForSync</tt> is
<tt>false</tt>.

    > curl --data @- -X POST  --dump - http://localhost:8529/document?collection=2957066
    { "Hallo" : "World" }

    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    location: /document/2957066/21401837
    etag: "21401837"

    {
      "_rev": 21401837,
      "_id": "2957066/21401837",
      "error": false
    }

Create a document in a known, named collection

    > curl --data @- -X POST  --dump - http://localhost:8529/document?collection=UnitTestsCollectionBasics
    { "Hallo" : "World" }

    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /document/73482/21532909
    etag: "21532909"

    {
      "_rev": 21532909,
      "_id": "73482/21532909",
      "error": false
    }

Create a document in a new, named collection

    --------------------------------------------------------------------------------
    > curl --data @- -X POST  --dump - http://localhost:8529/document?collection=UnitTestsCollectionNamed1332797165&createCollection=true
    { "Hallo" : "World" }

    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    location: /document/21663981/23105773
    etag: "23105773"

    {
      "_rev": 23105773,
      "_id": "21663981/23105773",
      "error": false
    }

Unknown collection identifier:

    > curl --data @- -X POST  --dump - http://localhost:8529/document?collection=123456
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

    > curl --data @- -X POST  --dump - http://localhost:8529/document?collection=73482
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

Using document handle:

    > curl --data @- -X POST  --dump - http://localhost:8529/document/73482/24678637
    { "World" : "Hallo" }

    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8

    {
      "_rev": 24744173,
      "_id": "73482/24678637",
      "error": false
    }

Unknown document handle:

    > curl --data @- -X POST  --dump - http://localhost:8529/document/73482/234567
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

    > curl --data @- -X POST \'-H if-match: "24875244"\' --dump - http://localhost:8529/document/73482/24875245
    { "World" : "Hallo" }

    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8

    {
      "_rev": 24875245,
      "_id": "73482/24875245",
      "error": true
    }

Last write wins:

    > curl --data @- -X POST \'-H if-match: "25071852"\' --dump - http://localhost:8529/document/73482/25071853?policy=last
    { "World" : "Hallo" }

    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8

    {
      "_rev": 25137389,
      "_id": "73482/25071853",
      "error": false
    }

Alternative to header field:

    > curl --data @- -X POST  --dump - http://localhost:8529/document/73482/25268461?rev=25268460
    { "World" : "Hallo" }

    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8

    {
      "_rev": 25268461,
      "_id": "73482/25268461",
      "error": true
    }

<hr>



<a name="1RestDocumentDelete"></a> <b>DELETE
/document/<em>document-handle</em></b>

Deletes the document identified by <em>document-handle</em>. If the
document exists and could be deleted, then a <tt>HTTP 204</tt> is
returned.

The body of the response contains a JSON object with the information
about the handle and the revision. The attribute <tt>_id</tt> contains
the known <em>document-handle</em> of the updated document, the
attribute <tt>_rev</tt> contains the known document revision.

If the document does not exists, then a <tt>HTTP 404</tt> is returned
and the body of the response contains an error document.

If an etag is supplied in the "If-Match" field, then the AvocadoDB
checks that the revision of the document is equal to the etag. If there
is a mismatch, then a <tt>HTTP 412</tt> conflict is returned and no
delete is performed.

<b>DELETE /document/<em>document-handle</em>?policy=<em>policy</em></b>

As before, if <em>policy</em> is <tt>error</tt>. If <em>policy</em> is
<tt>last</tt>, then the last write will win.

<b>DELETE /document/<em>document-handle</em>?rev=<em>etag</em></b>

You can also supply the etag using the parameter <tt>rev</tt> instead of
an "If-Match" header. You must never supply both the "If-Match" header
and the <tt>rev</tt> parameter.

<b>Examples</b>

Using document handle:

    > curl -X DELETE  --dump - http://localhost:8529/document/73482/25792749

    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8

    {
      "_rev": 25792749,
      "_id": "73482/25792749",
      "error": false
    }

Unknown document handle:

    > curl -X DELETE  --dump - http://localhost:8529/document/73482/234567

    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8

    {
      "errorMessage": "document /document/73482/234567 not found",
      "errorNum": 1202,
      "code": 404,
      "error": true
    }

Revision conflict:

    > curl -X DELETE \'-H if-match: "25923820"\' --dump - http://localhost:8529/document/73482/25923821

    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8

    {
      "_rev": 25923821,
      "_id": "73482/25923821",
      "error": true
    }

<hr>



<a name="1RestDocumentHead"></a> <b>HEAD
/document/<em>document-handle</em></b>

Like <tt>GET</tt>, but only returns the header fields and not the body.
You can use this call to get the current revision of a document or check
if the document was deleted.

<b>Examples</b>

    > curl -X HEAD  --dump - http://localhost:8529/document/73482/24416493

    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: "24416493"

<hr>



<a name="1RestDocumentReadAll"></a> <b>GET
/document?collection=<em>collection-identifier</em></b>

Returns a list of all URI for all documents from the collection
identified by <em>collection-identifier</em>.

Instead of a <em>collection-identifier</em>, a collection name can be
given.

<b>Examples</b>

    > curl -X GET  --dump - http://localhost:8529/document?collection=6627082

    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8

    {
      "documents": [
        "/document/6627082/24023277",
        "/document/6627082/24088813",
        "/document/6627082/24154349"
      ]
    }
