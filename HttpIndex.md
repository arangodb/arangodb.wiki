# HTTP Interface for Indexes

This is an introduction to AvocadoDB's Http interface for indexes in general. There are special section for

<ul><li><a href="IndexGeo">Geo Indexes</a></li><li><a href="IndexSkiplist">Skip-Lists</a></li><li><a href="IndexHash">Hash Indexes</a></li><li><a href="IndexPrioQueue">Priority Queues</a></li></ul>


<hr>

 <ol><li><a href="HttpIndex#wiki-1HttpIndexIntro">Indexes</a> </li><li><a href="HttpIndex#wiki-1HttpIndexResource">Address of an Index</a> </li><li><a href="HttpIndex#wiki-1HttpIndexHttp">Working with Indexes using HTTP</a> <ol><li><a href="HttpIndex#wiki-1HttpIndexRead">GET /_api/index/index-handle</a> </li><li><a href="HttpIndex#wiki-1HttpIndexCreate">POST /_api/index?collection=collection-identifier</a> </li><li><a href="HttpIndex#wiki-1HttpIndexDelete">DELETE /_api/index/index-handle</a> </li><li><a href="HttpIndex#wiki-1HttpIndexReadAll">GET /_api/index?collection=index-handle</a> </li></ol>



  </li></ol>



 <hr>



<a name="1HttpIndexIntro"></a>

## Indexes

<b>Index</b>: Indexes are used to allow fast access to documents. For each collection there is always the primary index which is a hash index for the document identifier. 




<b>Index Handle</b>: An index handle uniquely identifies an index in the database. It is a string and consists of a collection identifier and a index identifier separated by <tt>/</tt>. 




<b>Geo Index</b>: A geo index is used to find places on the surface of the earth fast. 




<b>Hash Index</b>: A hash index is used to find documents based on examples. 




<b>Skiplist Index</b>: A skiplist is used to find ranges of documents. 




<b>Priority Queue</b>: A priority queue based on an attribute of the documents. 




The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (POST, GET, PUT, DELETE).

<a name="1HttpIndexResource"></a>

## Address of an Index

All indexes in AvocadoDB have an unique handle. This index handle identifies an index and is managed by AvocadoDB. All indexes are found under the URI

<tt>[http://](http://)<em>server</em>:<em>port</em>/_api/index/<em>index-handle</em></tt>

For example: Assume that the index handle is <tt>7254820/63563528</tt> then the URL of that index is:

<tt>[http://localhost:8529/_api/index/7254820/63563528](http://localhost:8529/_api/index/7254820/63563528)</tt>

<a name="1HttpIndexHttp"></a>

## Working with Indexes using HTTP

<a name="1HttpIndexRead"></a>
<b>GET /_api/index/<em>index-handle</em></b>

The result is an objects describing the index. It has at least the following attributes:

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>type</tt>: The type of the collection.</li></ul>


All other attributes are type-dependent.

<b>Examples</b>



    > curl -X GET --dump - http://localhost:8529/_api/index/117843216/0
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "fields": [
        "_id"
      ],
      "id": "178409657/0",
      "type": "primary",
      "error": false
    }
 


 <hr>



<a name="1HttpIndexCreate"></a>
<b>POST /_api/index?collection=<em>collection-identifier</em></b>

Creates a new index in the collection <em>collection-identifier</em>. Expects an object containing the index details.

See <a href="IndexGeo">Geo Indexes</a>, <a href="IndexHash">Hash Indexes</a>, and <a href="IndexSkiplist">Skip-Lists</a> for details.

If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.

<b>Examples</b>



Creating a geo index with a location attribute:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/95560976
    { "type" : "geo", "fields" : [ "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "geoJson": false,
      "fields": [
        "b"
      ],
      "id": "161370297/162222265",
      "type": "geo",
      "isNewlyCreated": true,
      "error": false
    }


Creating a geo index with latitude and longitude attributes:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/99886352
    { "type" : "geo", "fields" : [ "e", "f" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "e",
        "f"
      ],
      "id": "164647097/165564601",
      "type": "geo",
      "isNewlyCreated": true,
      "error": false
    }


Creating an unique constraint:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/102901008
    { "type" : "hash", "unique" : true, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "167137465/168054969",
      "type": "hash",
      "isNewlyCreated": true,
      "unique": true,
      "error": false
    }


Creating a hash index:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/105981200
    { "type" : "hash", "unique" : false, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "169693369/171069625",
      "type": "hash",
      "isNewlyCreated": true,
      "unique": false,
      "error": false
    }


Creating a skip-list:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/109061392
    { "type" : "skiplist", "unique" : false, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "172249273/173166777",
      "type": "skiplist",
      "isNewlyCreated": true,
      "unique": false,
      "error": false
    }


Creating a unique skip-list:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/112141584
    { "type" : "skiplist", "unique" : true, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "174805177/175722681",
      "type": "skiplist",
      "isNewlyCreated": true,
      "unique": true,
      "error": false
    }
 


 <hr>



<a name="1HttpIndexDelete"></a>
<b>DELETE /_api/index/<em>index-handle</em></b>

Deletes an index with <em>index-handle</em>.

<b>Examples</b>



    > curl -X DELETE --dump - http://localhost:8529/_api/index/180506809/181424313
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "id": "180506809/181424313",
      "error": false
    }
 


 <hr>



<a name="1HttpIndexReadAll"></a>
<b>GET /_api/index?collection=<em>collection-identifier</em></b>

Returns an object with an attribute <tt>indexes</tt> containing a list of all index descriptions for the given collection. The same information is also available in the <tt>identifiers</tt> as hash map with the index handle as keys.

<b>Examples</b>



Return information about all indexes:

    > curl -X GET --dump - http://localhost:8529/_api/index/115221776
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "indexes": [
        {
          "fields": [
            "_id"
          ],
          "id": "176836793/0",
          "type": "primary"
        }
      ],
      "error": false,
      "identifiers": {
        "176836793/0": {
          "fields": [
            "_id"
          ],
          "id": "176836793/0",
          "type": "primary"
        }
      }
    }
 


 


