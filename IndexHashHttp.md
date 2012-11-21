# Accessing Hash Indexes via Http

If a suitable hash index exists, then <a href="HttpSimple#wiki-1HttpSimpleByExample">/_api/simple/by-example</a> will use this index to execute a query-by-example.

<ul><li><a href="IndexHashHttp">Accessing Hash Indexes via Http</a> <ul><li><a href="IndexHashHttp#wiki-1IndexHashHttpEnsureHash">POST /_api/index</a> </li><li><a href="IndexHashHttp#wiki-1IndexHashHttpByExample">POST /_api/simple/by-example</a> </li><li><a href="IndexHashHttp#wiki-1IndexHashHttpFirstExample">POST /_api/simple/first-example</a> </li></ul>
</li></ul>


  <a name="1IndexHashHttpEnsureHash"></a>
 XMLMISSING POST /_api/index XMLMISSING creates a hash index XMLMISSING 

 XMLMISSING POST /_api/index?collection= XMLMISSING collection-identifier XMLMISSING  XMLMISSING 

Creates a hash index for the collection  XMLMISSING collection-identifier XMLMISSING , if it does not already exist. The call expects an object containing the index details.

<ul><li><tt>type</tt>: must be equal to <tt>"hash"</tt>.</li></ul>


<ul><li><tt>fields</tt>: A list of attribute paths.</li></ul>


<ul><li><tt>unique</tt>: If <tt>true</tt>, then create a unique index.</li></ul>


If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the  XMLMISSING collection-identifier XMLMISSING  is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.

If the collection already contains documents and you try to create a unique hash index in such a way that there are documents violating the uniqueness, then a <tt>HTTP 400</tt> is returned.



Creating an unique constraint:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=102901008
    { "type" : "hash", "unique" : true, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "102901008/168054969",
      "type": "hash",
      "isNewlyCreated": true,
      "unique": true,
      "error": false
    }


Creating a hash index:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=105981200
    { "type" : "hash", "unique" : false, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "105981200/171069625",
      "type": "hash",
      "isNewlyCreated": true,
      "unique": false,
      "error": false
    }
 



<a name="1IndexHashHttpByExample"></a>
 XMLMISSING PUT /_api/simple/by-example XMLMISSING executes simple query "by-example" XMLMISSING 

 XMLMISSING PUT /_api/simple/by-example XMLMISSING 

This will find all documents matching a given example.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>example</tt>: The example.</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> for details.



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
 



<a name="1IndexHashHttpFirstExample"></a>
 XMLMISSING PUT /_api/simple/first-example XMLMISSING executes simple query "first-example" XMLMISSING 

 XMLMISSING PUT /_api/simple/first-example XMLMISSING 

This will return the first document matching a given example.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>example</tt>: The example.</li></ul>


Returns a result containing the document or <tt>HTTP 404</tt> if no document matched the example.



If a matching document was found:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/first-example
    { "collection" : "666351134", "example" : [ "a.j", 1, "a.k", 1 ] }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "error": false,
      "code": 200,
      "document": { "_rev": 668382750, "_id": "666351134/668382750", "a": { "k": 1, "j": 1, "l" : 10 }, "i": 1 }
    }


If no document was found:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/first-example
    { "collection" : "666351134", "example" : [ "a.j", 1, "a.k", 2 ] }
    
    HTTP/1.1 404 Not Found
    content-type: application/json
    
    {
      "errorMessage": "no match",
      "error": true,
      "code": 404,
      "errorNum": 404
    }
 

 


