# REST Interface for Documents

This is an introduction to ArangoDB's REST interface for documents.

<ul><li><a href="RestDocument">REST Interface for Documents</a> <ul><li><a href="RestDocument#wiki-1RestDocumentIntro">Documents, Identifiers, Handles</a> </li><li><a href="RestDocument#wiki-1RestDocumentResource">Address and ETag of an Document</a> </li><li><a href="RestDocument#wiki-1RestDocumentHttp">Working with Documents using REST</a> <ul><li><a href="RestDocument#wiki-1RestDocumentRead">GET /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentCreate">POST /_api/document?collection=collection-identifier</a> </li><li><a href="RestDocument#wiki-1RestDocumentReplace">PUT /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentUpdate">PATCH /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentDelete">DELETE /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentHead">HEAD /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentReadAll">GET /_api/document?collection=collection-identifier</a> </li></ul>


  </li></ul>
</li></ul>


  

<a name="1RestDocumentIntro"></a>

## Documents, Identifiers, Handles

 XMLMISSING Document XMLMISSING : Documents in ArangoDB are JSON objects. These objects can be nested (to any depth) and may contains lists. Each document is uniquely identified by its document handle. 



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


All documents contain two special fields, the document handle in <tt>_id</tt> and the etag aka document revision in <tt>_rev</tt>.

 XMLMISSING Document Handle XMLMISSING : A document handle uniquely identifies a document in the database. It is a string and consists of a collection identifier and a document identifier separated by <tt>/</tt>. 



 XMLMISSING Document Identifier XMLMISSING : A document identifier identifies a document in a given collection. It is an integer and is unique within the collection of the document. Currently, ArangoDB uses 64bit unsigned integers for document identifiers but this is an implementation detail that clients should not rely on. Additionally, as this datatype is not portable to all client languages, clients should rather use strings to store document identifiers locally. 



 XMLMISSING Document Revision XMLMISSING : As ArangoDB supports MVCC, documents can exist in more than one revision. The document revision is the MVCC token used to identify a particular revision of a document. It is an integer and unique within the list of document revision for a single document. Earlier revisions of a document have smaller numbers. Document revisions can be used to conditionally update, replace or delete documents in the database. In order to find a particular revision of a document, you need the document handle and the document revision.

ArangoDB currently uses 64bit unsigned integer values for document revisions. As this datatype is not portable to all client languages, clients should rather use strings to store document revision ids locally. 



 XMLMISSING Document Etag XMLMISSING : The document revision enclosed in double quotes. The revision is returned by several HTTP API methods in the <tt>Etag</tt> HTTP header. 



The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (POST, GET, PUT, DELETE). An identifier for the document revision is returned in the "ETag" header field. If you modify a document, you can use the "If-Match" field to detect conflicts. The revision of a document can be checking using the HTTP method HEAD.

<a name="1RestDocumentResource"></a>

## Address and ETag of an Document

All documents in ArangoDB have a document handle. This handle uniquely defines a document and is managed by ArangoDB. All documents are found under the URI:

<tt>[http://server:port/_api/document/document-handle](http://server:port/_api/document/document-handle)</tt>

For example: Assume that the document handle, which is stored in the <tt>_id</tt> field of the document, is <tt>7254820/362549736</tt>, then the URL of that document is:

<tt>[http://localhost:8529/_api/document/7254820/362549736](http://localhost:8529/_api/document/7254820/362549736)</tt>

Each document also has a document revision or etag with is returned in the "ETag" header field when requesting a document.

If you obtain a document using <tt>GET</tt> and you want to check if a newer revision is available, then you can use the "If-None-Match" header. If the document is unchanged, a <tt>HTTP 412</tt> is returned.

If you want to update or delete a document, then you can use the "If-Match" header. If the document has changed, then the operation is aborted and a <tt>HTTP 412</tt> is returned.

<a name="1RestDocumentHttp"></a>

## Working with Documents using REST

<a name="1RestDocumentRead"></a>
 XMLMISSING GET /_api/document XMLMISSING reads a document XMLMISSING 

 XMLMISSING GET /_api/document/ XMLMISSING document-handle XMLMISSING  XMLMISSING 

Returns the document identified by  XMLMISSING document-handle XMLMISSING . The returned document contains two special attributes: <tt>_id</tt> containing the document handle and <tt>_rev</tt> containing the revision.

If the document exists, then a <tt>HTTP 200</tt> is returned and the JSON representation of the document is the body of the response.

If the  XMLMISSING document-handle XMLMISSING  points to a non-existing document, then a <tt>HTTP 404</tt> is returned and the body contains an error document.

If the "If-None-Match" header is given, then it must contain exactly one etag. The document is returned, if it has a different revision than the given etag. Otherwise a <tt>HTTP 304</tt> is returned.

If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.



Use a document handle:

    > curl -X GET --dump - http://localhost:8529/_api/document/73482/28411694
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: "28411694"
    
    {
      "_rev": 28411694,
      "_id": "73482/28411694",
      "Hallo": "World"
    }


Use a document handle and an etag:

    > curl -X GET '-H if-none-match: "28542766"' --dump - http://localhost:8529/_api/document/73482/28542766
    
    HTTP/1.1 304 Not Modified
    content-type: text/plain;charset=utf-8
    etag: "28542766"


Unknown document handle:

    > curl -X GET --dump - http://localhost:8529/_api/document/73482/234567
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "document /_api/document/73482/234567 not found",
      "errorNum": 1202,
      "code": 404,
      "error": true
    }
 



<a name="1RestDocumentCreate"></a>
 XMLMISSING POST /_api/document XMLMISSING creates a document XMLMISSING 

 XMLMISSING POST /_api/document?collection= XMLMISSING collection-identifier XMLMISSING  XMLMISSING 

Creates a new document in the collection identified by the  XMLMISSING collection-identifier XMLMISSING . A JSON representation of the document must be passed as the body of the POST request.

If the document was created successfully, then a <tt>HTTP 201</tt> is returned and the "Location" header contains the path to the newly created document. The "ETag" header field contains the revision of the document.

The body of the response contains a JSON object with the same information. The attribute <tt>_id</tt> contains the document handle of the newly created document, the attribute <tt>_rev</tt> contains the document revision.

If the collection parameter <tt>waitForSync</tt> is <tt>false</tt>, then a <tt>HTTP 202</tt> is returned in order to indicate that the document has been accepted but not yet stored.

Optionally, the URL parameter  XMLMISSING waitForSync XMLMISSING  can be used to force synchronisation of the document creation operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

If the  XMLMISSING collection-identifier XMLMISSING  is unknown, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

If the body does not contain a valid JSON representation of a document, then a <tt>HTTP 400</tt> is returned and the body of the response contains an error document.

 XMLMISSING POST /_api/document?collection= XMLMISSING collection-name XMLMISSING &createCollection= XMLMISSING create-flag XMLMISSING  XMLMISSING 

Instead of a  XMLMISSING collection-identifier XMLMISSING , a  XMLMISSING collection-name XMLMISSING  can be used. If  XMLMISSING create-flag XMLMISSING  has a value of <tt>true</tt> or <tt>yes</tt>, then the collection is created if it does not yet exist. Other values for  XMLMISSING create-flag XMLMISSING  will be ignored so the collection must be present for the operation to succeed.



Create a document given a collection identifier <tt>161039</tt> for the collection named <tt>demo</tt>. Note that the revision identifier might or might by equal to the last part of the document handle. It generally will be equal, but there is no guaranty.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/document?collection=73482
    { "Hallo" : "World" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /_api/document/73482/26445614
    etag: "26445614"
    
    {
      "_rev": 26445614,
      "_id": "73482/26445614",
      "error": false
    }


Create a document in a collection with a collection-level <tt>waitForSync</tt> value of <tt>false</tt>.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/document?collection=2957066
    { "Hallo" : "World" }
    
    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    location: /_api/document/2957066/26576686
    etag: "26576686"
    
    {
      "_rev": 26576686,
      "_id": "2957066/26576686",
      "error": false
    }


Create a document in a collection with a collection-level <tt>waitForSync</tt> value of <tt>false</tt>, but with using  XMLMISSING waitForSync XMLMISSING  URL parameter.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/document?collection=2957066&waitForSync=true
    { "Hello" : "World" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /_api/document/2957066/26449614
    etag: "26449614"
    
    {
      "_rev": 26449614,
      "_id": "2957066/26449614",
      "error": false
    }


Create a document in a known, named collection

    > curl --data @- -X POST --dump - http://localhost:8529/_api/document?collection=example
    { "Hallo" : "World" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /_api/document/73482/26707758
    etag: "26707758"
    
    {
      "_rev": 26707758,
      "_id": "73482/26707758",
      "error": false
    }


Create a document in a new, named collection

    > curl --data @- -X POST --dump - http://localhost:8529/_api/document?collection=example&createCollection=true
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

    > curl --data @- -X POST --dump - http://localhost:8529/_api/document?collection=123456
    {}
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "collection /_api/collection/123456 not found",
      "errorNum": 1203,
      "code": 404,
      "error": true
    }


Illegal document:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/document?collection=73482
    { 1 : 2 }
    
    HTTP/1.1 400 Bad Request
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "expecting attribute name",
      "errorNum": 600,
      "code": 400,
      "error": true
    }
 



<a name="1RestDocumentReplace"></a>
 XMLMISSING PUT /_api/document XMLMISSING replaces a document XMLMISSING 

 XMLMISSING PUT /_api/document/ XMLMISSING document-handle XMLMISSING  XMLMISSING 

Completely updates (i.e. replaces) the document identified by  XMLMISSING document-handle XMLMISSING . If the document exists and can be updated, then a <tt>HTTP 201</tt> is returned and the "ETag" header field contains the new revision of the document.

If the new document passed in the body of the request contains the  XMLMISSING document-handle XMLMISSING  in the attribute <tt>_id</tt> and the revision in <tt>_rev</tt>, these attributes will be ignored. Only the URI and the "ETag" header are relevant in order to avoid confusion when using proxies.

Optionally, the URL parameter  XMLMISSING waitForSync XMLMISSING  can be used to force synchronisation of the document replacement operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

The body of the response contains a JSON object with the information about the handle and the revision. The attribute <tt>_id</tt> contains the known  XMLMISSING document-handle XMLMISSING  of the updated document, the attribute <tt>_rev</tt> contains the new document revision.

If the document does not exist, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

There are two ways for specifying the targeted document revision id for conditional replacements (i.e. replacements that will only be executed if the revision id found in the database matches the document revision id specified in the request):<ul><li>specifying the target revision in the <tt>rev</tt> URL parameter</li><li>specifying the target revision in the <tt>if-match</tt> HTTP header</li></ul>


Specifying a target revision is optional, however, if done, only one of the described mechanisms must be used (either the <tt>rev</tt> URL parameter or the <tt>if-match</tt> HTTP header). Regardless which mechanism is used, the parameter needs to contain the target document revision id as returned in the <tt>_rev</tt> attribute of a document or by an HTTP <tt>etag</tt> header.

For example, to conditionally replace a document based on a specific revision id, you the following request:  XMLMISSING PUT /_api/document/ XMLMISSING collection-identifier XMLMISSING / XMLMISSING document-identifier XMLMISSING ?rev= XMLMISSING etag XMLMISSING  XMLMISSING 

If a target revision id is provided in the request (e.g. via the  XMLMISSING etag XMLMISSING  value in the <tt>rev</tt> URL parameter above), ArangoDB will check that the revision id of the document found in the database is equal to the target revision id provided in the request. If there is a mismatch between the revision id, then by default a <tt>HTTP 409</tt> conflict is returned and no replacement is performed. ArangoDB will return an HTTP <tt>412 precondition failed</tt> response then.

The conditional update behavior can be overriden with the  XMLMISSING policy XMLMISSING  URL parameter:

 XMLMISSING PUT /_api/document/ XMLMISSING document-handle XMLMISSING ?policy= XMLMISSING policy XMLMISSING  XMLMISSING 

If  XMLMISSING policy XMLMISSING  is set to <tt>error</tt>, then the behavior is as before: replacements will fail if the revision id found in the database does not match the target revision id specified in the request.

If  XMLMISSING policy XMLMISSING  is set to <tt>last</tt>, then the replacement will succeed, even if the revision id found in the database does not match the target revision id specified in the request. You can use the <tt>last</tt>  XMLMISSING policy XMLMISSING  to force replacements.



Using document handle:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/document/73482/29853486
    { "World" : "Hallo" }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 29919022,
      "_id": "73482/29853486",
      "error": false
    }


Unknown document handle:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/document/73482/234567
    {}
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "document /_api/document/73482/234567 not found",
      "errorNum": 1202,
      "code": 404,
      "error": true
    }


Produce a revision conflict:

    > curl --data @- -X PUT '-H if-match: "30050093"' --dump - http://_api/localhost:8529/document/73482/30050094
    { "World" : "Hallo" }
    
    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 30050094,
      "_id": "73482/30050094",
      "error": true
    }


Last write wins:

    > curl --data @- -X PUT '-H if-match: "30246701"' --dump - http://localhost:8529/_api/document/73482/30246702?policy=last
    { "World" : "Hallo" }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 30312238,
      "_id": "73482/30246702",
      "error": false
    }


Alternative to header field:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/document/73482/30443310?rev=30443309
    { "World" : "Hallo" }
    
    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 30443310,
      "_id": "73482/30443310",
      "error": true
    }
 



<a name="1RestDocumentUpdate"></a>
 XMLMISSING PATCH /_api/document XMLMISSING patches a document XMLMISSING 

 XMLMISSING PATCH /_api/document/ XMLMISSING document-handle XMLMISSING  XMLMISSING 

Partially updates the document identified by  XMLMISSING document-handle XMLMISSING . The body of the request must contain a JSON document with the attributes to patch (the patch document). All attributes from the patch document will be added to the existing document if they do not yet exist, and overwritten in the existing document if they do exist there.

Setting an attribute value to <tt>null</tt> in the patch document will cause a value of <tt>null</tt> be saved for the attribute by default. If the intention is to delete existing attributes with the patch command, the URL parameter <tt>keepNull</tt> can be used with a value of <tt>false</tt>. This will modify the behavior of the patch command to remove any attributes from the existing document that are contained in the patch document with an attribute value of <tt>null</tt>.

Optionally, the URL parameter  XMLMISSING waitForSync XMLMISSING  can be used to force synchronisation of the document update operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

The body of the response contains a JSON object with the information about the handle and the revision. The attribute <tt>_id</tt> contains the known  XMLMISSING document-handle XMLMISSING  of the updated document, the attribute <tt>_rev</tt> contains the new document revision.

If the document does not exist, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

You can conditionally update a document based on a target revision id by using either the  XMLMISSING rev XMLMISSING  URL parameter or the <tt>if-match</tt> HTTP header. To control the update behavior in case there is a revision mismatch, you can use the  XMLMISSING policy XMLMISSING  parameter. This is the same as when replacing documents (see replacing documents for details).



    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/document/73482/7229681
    { "hello": "world" }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 11916057,
      "_id": "73482/7229681",
      "error": false
    }
    
    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/document/73482/7229681
    { "numbers": { "one": 1, "two": 2, "three": 3, "empty": null } }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 12309273,
      "_id": "73482/7229681",
      "error": false
    }
    
    > curl -X GET --dump - http://localhost:8529/_api/document/73482/7229681
    { "numbers": { "one": 1, "two": 2, "three": 3, "empty": null } }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "hello": "world",
      "numbers": {
        "empty": null,
        "one": 1,
        "two": 2,
        "three": 3
      },
      "_rev": 12309273,
      "_id": "73482/7229681"
    }
    
    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/document/73482/7229681?keepNull=false
    { "hello": null, "numbers": { "four": 4 } }
    
    {
      "_rev": 12571417,
      "_id": "73482/7229681",
      "error": false
    }
    
    > curl -X GET --dump - http://localhost:8529/_api/document/73482/7229681
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "numbers": {
        "empty": null,
        "one": 1,
        "two": 2,
        "three": 3,
        "four": 4,
      },
      "_rev": 12571417,
      "_id": "73482/7229681"
    }
 



<a name="1RestDocumentDelete"></a>
 XMLMISSING DELETE /_api/document XMLMISSING deletes a document XMLMISSING 

 XMLMISSING DELETE /_api/document/ XMLMISSING document-handle XMLMISSING  XMLMISSING 

Deletes the document identified by  XMLMISSING document-handle XMLMISSING . If the document exists and could be deleted, then a <tt>HTTP 204</tt> is returned.

The body of the response contains a JSON object with the information about the handle and the revision. The attribute <tt>_id</tt> contains the known  XMLMISSING document-handle XMLMISSING  of the updated document, the attribute <tt>_rev</tt> contains the known document revision.

If the document does not exist, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

You can conditionally delete a document based on a target revision id by using either the  XMLMISSING rev XMLMISSING  URL parameter or the <tt>if-match</tt> HTTP header. To control the update behavior in case there is a revision mismatch, you can use the  XMLMISSING policy XMLMISSING  parameter. This is the same as when replacing documents (see replacing documents for more details).

Optionally, the URL parameter  XMLMISSING waitForSync XMLMISSING  can be used to force synchronisation of the document deletion operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.



Using document handle:

    > curl -X DELETE --dump - http://localhost:8529/_api/document/73482/30967598
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 30967598,
      "_id": "73482/30967598",
      "error": false
    }


Unknown document handle:

    > curl -X DELETE --dump - http://localhost:8529/_api/document/73482/234567
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    {
      "errorMessage": "document /_api/document/73482/234567 not found",
      "errorNum": 1202,
      "code": 404,
      "error": true
    }


Revision conflict:

    > curl -X DELETE '-H if-match: "31098669"' --dump - http://localhost:8529/_api/document/73482/31098670
    
    HTTP/1.1 412 Precondition Failed
    content-type: application/json; charset=utf-8
    
    {
      "_rev": 31098670,
      "_id": "73482/31098670",
      "error": true
    }
 



<a name="1RestDocumentHead"></a>
 XMLMISSING HEAD /_api/document XMLMISSING reads a document header XMLMISSING 

 XMLMISSING HEAD /_api/document/ XMLMISSING document-handle XMLMISSING  XMLMISSING 

Like  XMLMISSING GET XMLMISSING , but only returns the header fields and not the body. You can use this call to get the current revision of a document or check if the document was deleted.



    > curl -X HEAD --dump - http://localhost:8529/_api/document/73482/29591342
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: "29591342"
 



<a name="1RestDocumentReadAll"></a>
 XMLMISSING GET /_api/document XMLMISSING reads all document XMLMISSING 

 XMLMISSING GET /_api/document?collection= XMLMISSING collection-identifier XMLMISSING  XMLMISSING 

Returns a list of all URI for all documents from the collection identified by  XMLMISSING collection-identifier XMLMISSING .

Instead of a  XMLMISSING collection-identifier XMLMISSING , a collection name can be given.



    > curl -X GET --dump - http://localhost:8529/_api/document?collection=6627082
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "documents": [
        "/document/6627082/29198126",
        "/document/6627082/29329198",
        "/document/6627082/29263662"
      ]
    }
 

 


