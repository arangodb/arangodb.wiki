# HTTP Interface for Indexes

This is an introduction to ArangoDB's Http interface for indexes in general. There are special sections for various index types.

<ul><li><a href="HttpIndex">HTTP Interface for Indexes</a> <ul><li><a href="HttpIndex#wiki-1HttpIndexIntro">Indexes</a> </li><li><a href="HttpIndex#wiki-1HttpIndexResource">Address of an Index</a> </li><li><a href="HttpIndex#wiki-1HttpIndexHttp">Working with Indexes using HTTP</a> <ul><li><a href="HttpIndex#wiki-1HttpIndexRead">GET /_api/index/index-handle</a> </li><li><a href="HttpIndex#wiki-1HttpIndexCreate">POST /_api/index?collection=collection-identifier</a> </li><li><a href="HttpIndex#wiki-1HttpIndexDelete">DELETE /_api/index/index-handle</a> </li><li><a href="HttpIndex#wiki-1HttpIndexReadAll">GET /_api/index?collection=index-handle</a> </li></ul>


  </li></ul>
</li></ul>


  

<a name="1HttpIndexIntro"></a>

## Indexes

 XMLMISSING Index XMLMISSING : Indexes are used to allow fast access to documents. For each collection there is always the primary index which is a hash index for the document identifier. 



 XMLMISSING Index Handle XMLMISSING : An index handle uniquely identifies an index in the database. It is a string and consists of a collection identifier and a index identifier separated by <tt>/</tt>. 



 XMLMISSING Geo Index XMLMISSING : A geo index is used to find places on the surface of the earth fast. 



 XMLMISSING Hash Index XMLMISSING : A hash index is used to find documents based on examples. 



 XMLMISSING Skiplist Index XMLMISSING : A skiplist is used to find ranges of documents. 



 XMLMISSING Priority Queue XMLMISSING : A priority queue based on an attribute of the documents. 



The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (POST, GET, PUT, DELETE).

<a name="1HttpIndexResource"></a>

## Address of an Index

All indexes in ArangoDB have an unique handle. This index handle identifies an index and is managed by ArangoDB. All indexes are found under the URI

<tt>[http://server:port/_api/index/index-handle](http://server:port/_api/index/index-handle)</tt>

For example: Assume that the index handle is <tt>7254820/63563528</tt> then the URL of that index is:

<tt>[http://localhost:8529/_api/index/7254820/63563528](http://localhost:8529/_api/index/7254820/63563528)</tt>

<a name="1HttpIndexHttp"></a>

## Working with Indexes using HTTP

<a name="1HttpIndexRead"></a>
 XMLMISSING GET /_api/index XMLMISSING reads an index XMLMISSING 

 XMLMISSING GET /_api/index/ XMLMISSING index-handle XMLMISSING  XMLMISSING 

The result is an objects describing the index. It has at least the following attributes:

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>type</tt>: The type of the collection.</li></ul>


All other attributes are type-dependent.



    > curl -X GET --dump - http://localhost:8529/_api/index/117843216/0
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "fields": [
        "_id"
      ],
      "id": "117843216/0",
      "type": "primary",
      "error": false
    }
 



<a name="1HttpIndexCreate"></a>
 XMLMISSING POST /_api/index XMLMISSING creates an index XMLMISSING 

 XMLMISSING POST /_api/index?collection= XMLMISSING collection-identifier XMLMISSING  XMLMISSING 

Creates a new index in the collection  XMLMISSING collection-identifier XMLMISSING . Expects an object containing the index details.

See <a href="IndexCapHttp">Accessing Cap Constraints via Http</a>, <a href="IndexGeoHttp">Accessing Geo Indexes via Http</a>, <a href="IndexHashHttp">Accessing Hash Indexes via Http</a>, and <a href="IndexSkiplistHttp">Accessing Skip-List Indexes via Http</a> for details. By default, non-unique indexes will be created. To change this, use the <tt>unique</tt> attribute in the index details and set its value to <tt>true</tt>.

If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the  XMLMISSING collection-identifier XMLMISSING  is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.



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


Creating a skip-list:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=109061392
    { "type" : "skiplist", "unique" : false, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "109061392/173166777",
      "type": "skiplist",
      "isNewlyCreated": true,
      "unique": false,
      "error": false
    }


Creating a unique skip-list:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=112141584
    { "type" : "skiplist", "unique" : true, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "112141584/175722681",
      "type": "skiplist",
      "isNewlyCreated": true,
      "unique": true,
      "error": false
    }
 



<a name="1HttpIndexDelete"></a>
 XMLMISSING DELETE /_api/index XMLMISSING deletes an index XMLMISSING 

 XMLMISSING DELETE /_api/index/ XMLMISSING index-handle XMLMISSING  XMLMISSING 

Deletes an index with  XMLMISSING index-handle XMLMISSING .



    > curl -X DELETE --dump - http://localhost:8529/_api/index/180506809/181424313
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "id": "180506809/181424313",
      "error": false
    }
 



<a name="1HttpIndexReadAll"></a>
 XMLMISSING GET /_api/index XMLMISSING reads all indexes of a collection XMLMISSING 

 XMLMISSING GET /_api/index?collection= XMLMISSING collection-identifier XMLMISSING  XMLMISSING 

Returns an object with an attribute <tt>indexes</tt> containing a list of all index descriptions for the given collection. The same information is also available in the <tt>identifiers</tt> as hash map with the index handle as keys.



Return information about all indexes:

    > curl -X GET --dump - http://localhost:8529/_api/index?collection=115221776
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "indexes": [
        {
          "fields": [
            "_id"
          ],
          "id": "115221776/0",
          "type": "primary"
        }
      ],
      "error": false,
      "identifiers": {
        "115221776/0": {
          "fields": [
            "_id"
          ],
          "id": "115221776/0",
          "type": "primary"
        }
      }
    }
 

 


