# HTTP Interface for Indexes

 <a href="HttpCollection">prev</a> | <a href="ImplementorManual">home</a> | <a href="IndexCapHttp">next</a> 
<ul><li><a href="HttpIndex">HTTP Interface for Indexes</a>
<ul><li><a href="HttpIndex#wiki-1HttpIndexIntro">Indexes</a></li>
<li><a href="HttpIndex#wiki-1HttpIndexResource">Address of an Index </a></li>
<li><a href="HttpIndex#wiki-1HttpIndexHttp">Working with Indexes using HTTP </a>
<ul><li><a href="HttpIndex#wiki-1HttpIndexRead">GET /_api/index/index-handle</a></li>
<li><a href="HttpIndex#wiki-1HttpIndexCreate">POST /_api/index?collection=collection-name</a></li>
<li><a href="HttpIndex#wiki-1HttpIndexDelete">DELETE /_api/index/index-handle</a></li>
<li><a href="HttpIndex#wiki-1HttpIndexReadAll">GET /_api/index?collection=index-handle</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HttpIndexIntro"></a>

## Indexes

This is an introduction to ArangoDB's Http interface for indexes in general. There are special sections for various index types.

 <tt>Index</tt>: Indexes are used to allow fast access to documents. For each collection there is always the primary index which is a hash index for the document key. This index cannot be dropped or changed.

Edge collections will also have an automatically created edges index, which cannot be modified.

Most user-land indexes can be created by defining the names of the attributes which should be indexed. Some index types allow indexing just one attribute (e.g. fulltext index) whereas other index types allow indexing multiple attributes.

Indexing system attributes such as <tt>_id</tt>, <tt>_key</tt>, <tt>_from</tt>, and <tt>_to</tt> is not supported by any index type. Manually creating an index that relies on any of these attributes is unsupported. 



 <tt>Index Handle</tt>: An index handle uniquely identifies an index in the database. It is a string and consists of a collection name and an index identifier separated by <tt>/</tt>. 



 <tt>Geo Index</tt>: A geo index is used to find places on the surface of the earth fast. 



 <tt>Hash Index</tt>: A hash index is used to find documents based on examples. 



 <tt>Edges Index</tt>: An edges index is automatically created for edge collections. It contains connections between vertex documents and is invoked when the connecting edges of a vertex are queried. There is no way to explicitly create or delete edge indexes. 



 <tt>Skiplist Index</tt>: A skiplist is used to find ranges of documents. 



 <tt>Fulltext Index</tt>: A fulltext index can be used to find words, or prefixes of words inside documents. A fulltext index can be set on one attribute only, and will index all words contained in documents that have a textual value in this attribute. Only words with a (specifyable) minimum length are indexed. Word tokenisation is done using the word boundary analysis provided by libicu, which is taking into account the selected language provided at server start. Words are indexed in their lower-cased form. The index supports complete match queries (full words) and prefix queries. 



The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (<tt>POST</tt>, <tt>GET</tt>, <tt>PUT</tt>, <tt>DELETE</tt>).

<a name="1HttpIndexResource"></a>

## Address of an Index 

All indexes in ArangoDB have an unique handle. This index handle identifies an index and is managed by ArangoDB. All indexes are found under the URI 

    http://server:port/_api/index/index-handle


For example: Assume that the index handle is <tt>demo/63563528</tt> then the URL of that index is: 

    http://localhost:8529/_api/index/demo/63563528


<a name="1HttpIndexHttp"></a>

## Working with Indexes using HTTP 

<a name="1HttpIndexRead"></a>
 <tt>GET /_api/index</tt> - reads an index

 <tt>GET /_api/index/<tt>index-handle</tt></tt>

The result is an objects describing the index. It has at least the following attributes:


<ul><li><tt>id</tt>: The identifier of the index.</li>
</ul>



<ul><li><tt>type</tt>: The type of the collection.</li>
</ul>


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
 <tt>POST /_api/index</tt> - creates an index

 <tt>POST /_api/index?collection=<tt>collection-name</tt></tt>

Creates a new index in the collection <tt>collection-name</tt>. Expects an object containing the index details.

The type of the index to be created must specified in the <tt>type</tt> attribute of the index details. Depending on the index type, additional other attributes may need to specified in the request in order to create the index.

See <a href="IndexCapHttp">Accessing Cap Constraints via Http</a>, <a href="IndexGeoHttp">Accessing Geo Indexes via Http</a>, <a href="IndexHashHttp">Accessing Hash Indexes via Http</a>, <a href="IndexFulltextHttp">Accessing Fulltext Indexes via Http</a>, and <a href="IndexSkiplistHttp">Accessing Skip-List Indexes via Http</a> for details.

Most indexes (a notable exception being the cap constraint) require the list of attributes to be indexed in the <tt>fields</tt> attribute of the index details. Depending on the index type, a single attribute or multiple attributes may be indexed.

Indexing system attributes such as <tt>_id</tt>, <tt>_key</tt>, <tt>_from</tt>, and <tt>_to</tt> is not supported by any index type. Manually creating an index that relies on any of these attributes is unsupported.

Some indexes can be created as unique or non-unique variants. Uniqueness can be controlled for most indexes by specifying the <tt>unique</tt> in the index details. Setting it to <tt>true</tt> will create a unique index. Setting it to <tt>false</tt> or omitting the <tt>unique</tt> attribute will create a non-unique index.

Note that the following index types do not support uniqueness, and using the <tt>unique</tt> attribute with these types may lead to an error:
<ul><li>cap constraints</li>
<li>fulltext indexes</li>
</ul>


If the index does not already exist and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.



Creating a unique constraint:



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


Creating a fulltext index:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=109061392
    { "type" : "fulltext", "fields" : [ "text" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "text"
      ],
      "id": "109061392/1748352392",
      "type": "fulltext",
      "isNewlyCreated": true,
      "error": false
    }
 



<a name="1HttpIndexDelete"></a>
 <tt>DELETE /_api/index</tt> - deletes an index

 <tt>DELETE /_api/index/<tt>index-handle</tt></tt>

Deletes an index with <tt>index-handle</tt>.





    > curl -X DELETE --dump - http://localhost:8529/_api/index/180506809/181424313
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "id": "180506809/181424313",
      "error": false
    }
 



<a name="1HttpIndexReadAll"></a>
 <tt>GET /_api/index</tt> - reads all indexes of a collection

 <tt>GET /_api/index?collection=<tt>collection-name</tt></tt>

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
 

 


