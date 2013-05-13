# REST Interface for Documents

 prev | <a href="ImplementorManual">home</a> | <a href="RestEdge">next</a> 
<ul><li><a href="RestDocument">REST Interface for Documents</a>
<ul><li><a href="RestDocument#wiki-1RestDocumentIntro">Documents, Identifiers, Handles </a></li>
<li><a href="RestDocument#wiki-1RestDocumentResource">Address and ETag of a Document </a></li>
<li><a href="RestDocument#wiki-1RestDocumentHttp">Working with Documents using REST </a>
<ul><li><a href="RestDocument#wiki-1RestDocumentRead">GET /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentCreate">POST /_api/document?collection=collection-name</a></li>
<li><a href="RestDocument#wiki-1RestDocumentReplace">PUT /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentUpdate">PATCH /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentDelete">DELETE /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentHead">HEAD /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentReadAll">GET /_api/document?collection=collection-name</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1RestDocumentIntro"></a>

## Documents, Identifiers, Handles 

This is an introduction to ArangoDB's REST interface for documents.

 <tt>Document</tt>: Documents in ArangoDB are JSON objects. These objects can be nested (to any depth) and may contains lists. Each document is uniquely identified by its document handle. 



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


All documents contain special attributes: the document handle in <tt>_id</tt>, the document's unique key in <tt>_key</tt> and and the etag aka document revision in <tt>_rev</tt>. The value of the <tt>_key</tt> attribute can be specified by the user when creating a document. <tt>_id</tt> and <tt>_key</tt> values are immutable once the document has been created. The <tt>_rev</tt> value is maintained by ArangoDB autonomously.

 <tt>Document Handle</tt>: A document handle uniquely identifies a document in the database. It is a string and consists of a collection name and a document key separated by <tt>/</tt>. 



 <tt>Document Key</tt>: A document key uniquely identifies a document in a given collection. It can and should be used by clients when specific documents are searched. Document keys are stored in the <tt>_key</tt> attribute of documents. The key values are automatically indexed by ArangoDB so looking up a document by its key is regularly a fast operation. The <tt>_key</tt> value of a document is immutable once the document has been created.

By default, ArangoDB will auto-generate a document key if no <tt>_key</tt> attribute is specified, and use the user-specified <tt>_key</tt> otherwise.

This behavior can be changed on a per-collection level by creating collections with the <tt>keyOptions</tt> attribute.

Using <tt>keyOptions</tt> it is possible to disallow user-specified keys completely, or to force a specific regime for auto-generating the <tt>_key</tt> values. 



 <tt>Document Revision</tt>: As ArangoDB supports MVCC, documents can exist in more than one revision. The document revision is the MVCC token used to identify a particular revision of a document. It is a string value currently containing an integer number and is unique within the list of document revisions for a single document. Document revisions can be used to conditionally update, replace or delete documents in the database. In order to find a particular revision of a document, you need the document handle and the document revision.

ArangoDB currently uses 64bit unsigned integer values to maintain document revisions internally. When returning document revisions to clients, ArangoDB will put them into a string to ensure the revision id is not clipped by clients that do not support big integers. Clients should treat the revision id returned by ArangoDB as an opaque string when they store or use it locally. This will allow ArangoDB to change the format of revision ids later if this should be required. Clients can use revisions ids to perform simple equality/non-equality comparisons (e.g. to check whether a document has changed or not), but they should not use revision ids to perform greater/less than comparisions with them to check if a document revision is older than one another, even if this might work for some cases.

Note: revision ids have been returned as integers up to including ArangoDB 1.1 



 <tt>Document Etag</tt>: The document revision enclosed in double quotes. The revision is returned by several HTTP API methods in the <tt>Etag</tt> HTTP header. 



The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (<tt>POST</tt>, <tt>GET</tt>, <tt>PUT</tt>, <tt>DELETE</tt>). There is also a partial update method, which is mapped to the HTTP <tt>PATCH</tt> method.

An identifier for the document revision is returned in the <tt>ETag</tt> header field. If you modify a document, you can use the <tt>If-Match</tt> field to detect conflicts. The revision of a document can be checking using the HTTP method <tt>HEAD</tt>.

<a name="1RestDocumentResource"></a>

## Address and ETag of a Document 

All documents in ArangoDB have a document handle. This handle uniquely defines a document and is managed by ArangoDB. All documents are found under the URI: 

    http://server:port/_api/document/document-handle


For example: Assume that the document handle, which is stored in the <tt>_id</tt> attribute of the document, is <tt>demo/362549736</tt>, then the URL of that document is: 

    http://localhost:8529/_api/document/demo/362549736


Each document also has a document revision or etag with is returned in the "ETag" header field when requesting a document.

If you obtain a document using <tt>GET</tt> and you want to check if a newer revision is available, then you can use the <tt>If-None-Match</tt> header. If the document is unchanged, a <tt>HTTP 412</tt> is returned.

If you want to update or delete a document, then you can use the <tt>If-Match</tt> header. If the document has changed, then the operation is aborted and a <tt>HTTP 412</tt> is returned.

<a name="1RestDocumentHttp"></a>

## Working with Documents using REST 

<a name="1RestDocumentRead"></a>
 <tt>GET /_api/document/<tt>document-handle</tt></tt> - reads a document



document-handle (string,required)



If-None-Match (string,optional) If the "If-None-Match" header is given, then it must contain exactly one etag. The document is returned, if it has a different revision than the given etag. Otherwise a <tt>HTTP 304</tt> is returned.

If-Match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Returns the document identified by <tt>document-handle</tt>. The returned document contains two special attributes: <tt>_id</tt> containing the document handle and <tt>_rev</tt> containing the revision.



 is returned if the document was found

 is returned if the document or collection was not found

 is returned if the "If-None-Match" header is given and the document has same version

 is returned if a "If-Match" header or <tt>rev</tt> is given and the found document has a different version



Use a document handle:



    unix> curl --dump - http://localhost:8529/_api/document/products/25510311
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: "25510311"
    
    { 
      "hallo" : "world", 
      "_id" : "products/25510311", 
      "_rev" : "25510311", 
      "_key" : "25510311" 
    }
    
 Use a document handle and an etag:



    unix> curl --header 'if-none-match: "35013031"' --dump - http://localhost:8529/_api/document/products/35013031
    
 Unknown document handle:



    unix> curl --dump - http://localhost:8529/_api/document/products/unknownhandle
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    { 
      "error" : true, 
      "errorMessage" : "document /_api/document/products/unknownhandle not found", 
      "code" : 404, 
      "errorNum" : 1202 
    }
    
 



<a name="1RestDocumentCreate"></a>
 <tt>POST /_api/document</tt> - creates a document



collection (string,required) The collection name.

createCollection (boolean,optional) If this parameter has a value of <tt>true</tt> or <tt>yes</tt>, then the collection is created if it does not yet exist. Other values will be ignored so the collection must be present for the operation to succeed.

waitForSync (boolean,optional) Wait until document has been sync to disk.

 Creates a new document in the collection named <tt>collection</tt>. A JSON representation of the document must be passed as the body of the POST request.

If the document was created successfully, then the "Location" header contains the path to the newly created document. The "ETag" header field contains the revision of the document.

The body of the response contains a JSON object with the following attributes:


<ul><li><tt>_id</tt> contains the document handle of the newly created document</li>
<li><tt>_key</tt> contains the document key</li>
<li><tt>_rev</tt> contains the document revision</li>
</ul>


If the collection parameter <tt>waitForSync</tt> is <tt>false</tt>, then the call returns as soon as the document has been accepted. It will not wait, until the documents has been sync to disk.

Optionally, the URL parameter <tt>waitForSync</tt> can be used to force synchronisation of the document creation operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the <tt>waitForSync</tt> URL parameter can be used to force synchronisation of just this specific operations. To use this, set the <tt>waitForSync</tt> parameter to <tt>true</tt>. If the <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The <tt>waitForSync</tt> URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.



 is returned if the document was created sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the document was created sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the body does not contain a valid JSON representation of a document. The response body contains an error document in this case.

 is returned if the collection specified by <tt>collection</tt> is unknown. The response body contains an error document in this case.



Create a document given a collection named <tt>products</tt>. Note that the revision identifier might or might not by equal to the auto-generated key.



    unix> curl -X POST --data @- --dump - http://localhost:8529/_api/document?collection=products
    { "Hello": "World" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    etag: "19939751"
    location: /_api/document/products/19939751
    
    { 
      "error" : false, 
      "_id" : "products/19939751", 
      "_rev" : "19939751", 
      "_key" : "19939751" 
    }
    
 Create a document in a collection named <tt>products</tt> with a collection-level <tt>waitForSync</tt> value of <tt>false</tt>.



    unix> curl -X POST --data @- --dump - http://localhost:8529/_api/document?collection=products
    { "Hello": "World" }
    
    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    etag: "22561191"
    location: /_api/document/products/22561191
    
    { 
      "error" : false, 
      "_id" : "products/22561191", 
      "_rev" : "22561191", 
      "_key" : "22561191" 
    }
    
 Create a document in a collection with a collection-level <tt>waitForSync</tt> value of <tt>false</tt>, but using the <tt>waitForSync</tt> URL parameter.



    unix> curl -X POST --data @- --dump - http://localhost:8529/_api/document?collection=products&waitForSync=true
    { "Hello": "World" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    etag: "21184935"
    location: /_api/document/products/21184935
    
    { 
      "error" : false, 
      "_id" : "products/21184935", 
      "_rev" : "21184935", 
      "_key" : "21184935" 
    }
    
 Create a document in a new, named collection



    unix> curl -X POST --data @- --dump - http://localhost:8529/_api/document?collection=products&createCollection=true
    { "Hello": "World" }
    
    HTTP/1.1 202 Accepted
    content-type: application/json; charset=utf-8
    etag: "30097831"
    location: /_api/document/products/30097831
    
    { 
      "error" : false, 
      "_id" : "products/30097831", 
      "_rev" : "30097831", 
      "_key" : "30097831" 
    }
    
 Unknown collection name:



    unix> curl -X POST --data @- --dump - http://localhost:8529/_api/document?collection=products
    { "Hello": "World" }
    
    HTTP/1.1 404 Not Found
    content-type: application/json; charset=utf-8
    
    { 
      "error" : true, 
      "errorMessage" : "collection /_api/collection/products not found", 
      "code" : 404, 
      "errorNum" : 1203 
    }
    
 Illegal document:



    unix> curl -X POST --data @- --dump - http://localhost:8529/_api/document?collection=products
    { 1: "World" }
    
    HTTP/1.1 400 Bad Request
    content-type: application/json; charset=utf-8
    
    { 
      "error" : true, 
      "errorMessage" : "expecting attribute name", 
      "code" : 400, 
      "errorNum" : 600 
    }
    
 



<a name="1RestDocumentReplace"></a>
 <tt>PUT /_api/document/<tt>document-handle</tt></tt> - replaces a document



document-handle (string,required)

 Completely updates (i.e. replaces) the document identified by <tt>document-handle</tt>. If the document exists and can be updated, then a <tt>HTTP 201</tt> is returned and the "ETag" header field contains the new revision of the document.

If the new document passed in the body of the request contains the <tt>document-handle</tt> in the attribute <tt>_id</tt> and the revision in <tt>_rev</tt>, these attributes will be ignored. Only the URI and the "ETag" header are relevant in order to avoid confusion when using proxies.

Optionally, the URL parameter <tt>waitForSync</tt> can be used to force synchronisation of the document replacement operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the <tt>waitForSync</tt> URL parameter can be used to force synchronisation of just specific operations. To use this, set the <tt>waitForSync</tt> parameter to <tt>true</tt>. If the <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The <tt>waitForSync</tt> URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

The body of the response contains a JSON object with the information about the handle and the revision. The attribute <tt>_id</tt> contains the known <tt>document-handle</tt> of the updated document, the attribute <tt>_rev</tt> contains the new document revision.

If the document does not exist, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

There are two ways for specifying the targeted document revision id for conditional replacements (i.e. replacements that will only be executed if the revision id found in the database matches the document revision id specified in the request):
<ul><li>specifying the target revision in the <tt>rev</tt> URL parameter</li>
<li>specifying the target revision in the <tt>if-match</tt> HTTP header</li>
</ul>


Specifying a target revision is optional, however, if done, only one of the described mechanisms must be used (either the <tt>rev</tt> URL parameter or the <tt>if-match</tt> HTTP header). Regardless which mechanism is used, the parameter needs to contain the target document revision id as returned in the <tt>_rev</tt> attribute of a document or by an HTTP <tt>etag</tt> header.

For example, to conditionally replace a document based on a specific revision id, you the following request:  <tt>PUT /_api/document/<tt>document-handle</tt>?rev=<tt>etag</tt></tt>

If a target revision id is provided in the request (e.g. via the <tt>etag</tt> value in the <tt>rev</tt> URL parameter above), ArangoDB will check that the revision id of the document found in the database is equal to the target revision id provided in the request. If there is a mismatch between the revision id, then by default a <tt>HTTP 412</tt> conflict is returned and no replacement is performed.

The conditional update behavior can be overriden with the <tt>policy</tt> URL parameter:

 <tt>PUT /_api/document/<tt>document-handle</tt>?policy=<tt>policy</tt></tt>

If <tt>policy</tt> is set to <tt>error</tt>, then the behavior is as before: replacements will fail if the revision id found in the database does not match the target revision id specified in the request.

If <tt>policy</tt> is set to <tt>last</tt>, then the replacement will succeed, even if the revision id found in the database does not match the target revision id specified in the request. You can use the <tt>last</tt> <tt>policy</tt> to force replacements.



 is returned if the document was created sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the document was created sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the body does not contain a valid JSON representation of a document. The response body contains an error document in this case.

 is returned if collection or the document was not found

 is returned if a "If-Match" header or <tt>rev</tt> is given and the found document has a different version



Using document handle:



    unix> curl -X PUT --data @- --dump - http://localhost:8529/_api/document/products/33440167
    {}
    
 Unknown document handle:



    unix> curl -X PUT --data @- --dump - http://localhost:8529/_api/document/products/36454823
    {}
    
 Produce a revision conflict:



    unix> curl -X PUT --data @- --dump - http://localhost:8529/_api/document/products/28524967
    {}
    
 Last write wins:



    unix> curl -X PUT --data @- --dump - http://localhost:8529/_api/document/products/23937447
    {}
    
 Alternative to header field:



    unix> curl -X PUT --data @- --dump - http://localhost:8529/_api/document/products/26952103
    {}
    
 



<a name="1RestDocumentUpdate"></a>
 <tt>PATCH /_api/document/<tt>document-handle</tt></tt> - patches a document



document-handle (string,required)

 Partially updates the document identified by <tt>document-handle</tt>. The body of the request must contain a JSON document with the attributes to patch (the patch document). All attributes from the patch document will be added to the existing document if they do not yet exist, and overwritten in the existing document if they do exist there.

Setting an attribute value to <tt>null</tt> in the patch document will cause a value of <tt>null</tt> be saved for the attribute by default. If the intention is to delete existing attributes with the patch command, the URL parameter <tt>keepNull</tt> can be used with a value of <tt>false</tt>. This will modify the behavior of the patch command to remove any attributes from the existing document that are contained in the patch document with an attribute value of <tt>null</tt>.

Optionally, the URL parameter <tt>waitForSync</tt> can be used to force synchronisation of the document update operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the <tt>waitForSync</tt> URL parameter can be used to force synchronisation of just specific operations. To use this, set the <tt>waitForSync</tt> parameter to <tt>true</tt>. If the <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The <tt>waitForSync</tt> URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

The body of the response contains a JSON object with the information about the handle and the revision. The attribute <tt>_id</tt> contains the known <tt>document-handle</tt> of the updated document, the attribute <tt>_rev</tt> contains the new document revision.

If the document does not exist, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

You can conditionally update a document based on a target revision id by using either the <tt>rev</tt> URL parameter or the <tt>if-match</tt> HTTP header. To control the update behavior in case there is a revision mismatch, you can use the <tt>policy</tt> parameter. This is the same as when replacing documents (see replacing documents for details).



 is returned if the document was created sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the document was created sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the body does not contain a valid JSON representation of a document. The response body contains an error document in this case.

 is returned if collection or the document was not found

 is returned if a "If-Match" header or <tt>rev</tt> is given and the found document has a different version





    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/document/73482/7229681
    { "hello": "world" }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": "11916057",
      "_id": "73482/7229681",
      "error": false
    }
    
    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/document/73482/7229681
    { "numbers": { "one": 1, "two": 2, "three": 3, "empty": null } }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": "12309273",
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
      "_rev": "12309273",
      "_id": "73482/7229681"
    }
    
    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/document/73482/7229681?keepNull=false
    { "hello": null, "numbers": { "four": 4 } }
    
    {
      "_rev": "12571417",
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
      "_rev": "12571417",
      "_id": "73482/7229681"
    }
 



<a name="1RestDocumentDelete"></a>
 <tt>DELETE /_api/document/<tt>document-handle</tt></tt> - deletes a document



document-handle (string,required)

 Deletes the document identified by <tt>document-handle</tt>. If the document exists and could be deleted, then a <tt>HTTP 200</tt> is returned.

The body of the response contains a JSON object with the information about the handle and the revision. The attribute <tt>_id</tt> contains the known <tt>document-handle</tt> of the updated document, the attribute <tt>_rev</tt> contains the known document revision.

If the document does not exist, then a <tt>HTTP 404</tt> is returned and the body of the response contains an error document.

You can conditionally delete a document based on a target revision id by using either the <tt>rev</tt> URL parameter or the <tt>if-match</tt> HTTP header. To control the update behavior in case there is a revision mismatch, you can use the <tt>policy</tt> parameter. This is the same as when replacing documents (see replacing documents for more details).

Optionally, the URL parameter <tt>waitForSync</tt> can be used to force synchronisation of the document deletion operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the <tt>waitForSync</tt> URL parameter can be used to force synchronisation of just specific operations. To use this, set the <tt>waitForSync</tt> parameter to <tt>true</tt>. If the <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The <tt>waitForSync</tt> URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.



 is returned if the document was deleted sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the document was deleted sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the collection or the document was not found. The response body contains an error document in this case.

 is returned if a "If-Match" header or <tt>rev</tt> is given and the current document has a different version



Using document handle:



    > curl -X DELETE --dump - http://localhost:8529/_api/document/73482/30967598
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "_rev": "30967598",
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
      "_rev": "31098670",
      "_id": "73482/31098670",
      "error": true
    }
 



<a name="1RestDocumentHead"></a>
 <tt>HEAD /_api/document/<tt>document-handle</tt></tt> - reads a document header



document-handle (string,required)

 Like <tt>GET</tt>, but only returns the header fields and not the body. You can use this call to get the current revision of a document or check if the document was deleted.



 is returned if the document was found

 is returned if the document or collection was not found

 is returned if the "If-None-Match" header is given and the document has same version

 is returned if a "If-Match" header or <tt>rev</tt> is given and the found document has a different version





    unix> curl -X HEAD --dump - http://localhost:8529/_api/document/products/38158759
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: "38158759"
    
 



<a name="1RestDocumentReadAll"></a>
reads all documents from collection

 <tt>GET /_api/document</tt> - reads all documents from collection



collection (string,required)

 Returns a list of all URI for all documents from the collection identified by <tt>collection</tt>.





    unix> curl --dump - http://localhost:8529/_api/document/?collection=products
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    { 
      "documents" : [ 
        "/_api/document/products/32194983", 
        "/_api/document/products/31474087", 
        "/_api/document/products/31932839" 
      ] 
    }
    
 

 


