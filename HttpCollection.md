# HTTP Interface for Collections

 <a href="HttpSimple">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpIndex">next</a> 
<ul><li><a href="HttpCollection">HTTP Interface for Collections</a>
<ul><li><a href="HttpCollection#wiki-1HttpCollectionIntro">Collections </a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionResource">Address of a Collection </a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionHttp">Working with Collections using HTTP </a>
<ul><li><a href="HttpCollection#wiki-1HttpCollectionConstructor">Creating and Deleting Collections </a>
<ul><li><a href="HttpCollection#wiki-1HttpCollectionCreate">POST /_api/collection</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionDelete">DELETE /_api/collection/collection-name</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionTruncate">PUT /_api/collection/collection-name/truncate</a></li>
</ul>
</li>
<li><a href="HttpCollection#wiki-1HttpCollectionReading">Getting Information about a Collection </a>
<ul><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-name</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionReadProperties">GET /_api/collection/collection-name/properties</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionReadCount">GET /_api/collection/collection-name/count</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionReadFigures">GET /_api/collection/collection-name/figures</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionReadRevision">GET /_api/collection/collection-name/revision</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionReadAll">GET /_api/collection/</a></li>
</ul>
</li>
<li><a href="HttpCollection#wiki-1HttpCollectionChanging">Modifying a Collection </a>
<ul><li><a href="HttpCollection#wiki-1HttpCollectionLoad">PUT /_api/collection/collection-name/load</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionUnload">PUT /_api/collection/collection-name/unload</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionProperties">PUT /_api/collection/collection-name/properties</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionRename">PUT /_api/collection/collection-name/rename</a> </li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HttpCollectionIntro"></a>

## Collections 

This is an introduction to ArangoDB's Http interface for collections.

 <tt>Collection</tt>: A collection consists of documents. It is uniquely identified by the server via its collection identifier. It also has a unique name that clients should use to identify and access it. Collections have a type that is specified by the user when the collection is created. There currently are <em>document</em> and <em>edge</em> collections. The default type is <em>document</em>. 



 <tt>Collection Identifier</tt>: A collection identifier identifies a collection in a database. It is a string value and is unique within the database. Up to including ArangoDB 1.1, the collection identifier has been a client's primary means to access collections. Starting with ArangoDB 1.2, clients should instead use a collection's unique name to access a collection instead of its identifier.

ArangoDB currently uses 64bit unsigned integer values to maintain collection ids internally. When returning collection ids to clients, ArangoDB will put them into a string to ensure the collection id is not clipped by clients that do not support big integers. Clients should treat the collection ids returned by ArangoDB as opaque strings when they store or use it locally.

Note: collection ids have been returned as integers up to including ArangoDB 1.1 



 <tt>Collection Name</tt>: A collection name identifies a collection in a database. It is a string and is unique within the database. Unlike the collection identifier it is supplied by the creator of the collection. The collection name must consist of letters, digits and the characters <tt>_</tt> (underscore), <tt>-</tt> (dash), and <tt>:</tt> (colon). Please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a> for more information on valid collection names. 



 <tt>Key Generator</tt>: ArangoDB allows using key generators for each collection. Key generators have the purpose of auto-generating values for the <tt>_key</tt> attribute of a document if none was specified by the user.

By default, ArangoDB will use the <tt>traditional</tt> key generator. The <tt>traditional</tt> key generator will auto-generate key values that are strings with ever-increasing numbers. The increment values it uses are non-deterministic.

Contrary, the <tt>autoincrement</tt> key generator will auto-generate deterministic key values. Both the start value and the increment value can be defined when the collection is created. The default start value is 0 and the default increment is 1, meaning the key values it will create by default are: 

    1, 2, 3, 4, 5, ...


When creating a collection with the <tt>autoincrement</tt> key generator and an <tt>increment</tt> of <tt>5</tt>, the generated keys would be: 

    1, 6, 11, 16, 21, ...__~3__ 



The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (<tt>POST</tt>, <tt>GET</tt>, <tt>PUT</tt>, <tt>DELETE</tt>).

<a name="1HttpCollectionResource"></a>

## Address of a Collection 

All collections in ArangoDB have an unique identifier and a unique name. ArangoDB internally uses the collection's unique identifier to look up collections. This identifier however is managed by ArangoDB and the user has no control over it. In order to allow users use their own names, each collection also has a unique name, which is specified by the user. To access a collection from the user perspective, the collection name should be used, i.e.: 

    http://server:port/_api/collection/collection-name


For example: Assume that the collection identifier is <tt>7254820</tt> and the collection name is <tt>demo</tt>, then the URL of that collection is: 

    http://localhost:8529/_api/collection/demo


<a name="1HttpCollectionHttp"></a>

## Working with Collections using HTTP 

<a name="1HttpCollectionConstructor"></a>

### Creating and Deleting Collections 

<a name="1HttpCollectionCreate"></a>
 <tt>POST /_api/collection</tt> - creates a collection

 Creates an new collection with a given name. The request must contain an object with the following attributes.


<ul><li><tt>name</tt>: The name of the collection.</li>
</ul>



<ul><li><tt>waitForSync</tt> (optional, default: false): If <tt>true</tt> then the data is synchronised to disk before returning from a create or update of an document.</li>
</ul>



<ul><li><tt>journalSize</tt> (optional, default is a <a href="CommandLine#wiki-1CommandLineArangod">configuration parameter</a>): The maximal size of a journal or datafile. Note that this also limits the maximal size of a single object. Must be at least 1MB.</li>
</ul>



<ul><li><tt>isSystem</tt> (optional, default is <tt>false</tt>): If <tt>true</tt>, create a system collection. In this case <tt>collection-name</tt> should start with an underscore. End users should normally create non-system collections only. API implementors may be required to create system collections in very special occasions, but normally a regular collection will do.</li>
</ul>



<ul><li><tt>isVolatile</tt> (optional, default is <tt>false</tt>): If <tt>true</tt> then the collection data is kept in-memory only and not made persistent. Unloading the collection will cause the collection data to be discarded. Stopping or re-starting the server will also cause full loss of data in the collection. Setting this option will make the resulting collection be slightly faster than regular collections because ArangoDB does not enforce any synchronisation to disk and does not calculate any CRC checksums for datafiles (as there are no datafiles).This option should threrefore be used for cache-type collections only, and not for data that cannot be re-created otherwise.</li>
</ul>



<ul><li><tt>keyOptions</tt> (optional) additional options for key generation. If specified, then <tt>keyOptions</tt> should be a JSON array containing the following attributes (note: some of them are optional):
<ul><li><tt>type</tt>: specifies the type of the key generator. The currently available generators are <tt>traditional</tt> and <tt>autoincrement</tt>.</li>
<li><tt>allowUserKeys</tt>: if set to <tt>true</tt>, then it is allowed to supply own key values in the <tt>_key</tt> attribute of a document. If set to <tt>false</tt>, then the key generator will solely be responsible for generating keys and supplying own key values in the <tt>_key</tt> attribute of documents is considered an error.</li>
<li><tt>increment</tt>: increment value for <tt>autoincrement</tt> key generator. Not used for other key generator types.</li>
<li><tt>offset</tt>: initial offset value for <tt>autoincrement</tt> key generator. Not used for other key generator types.</li>
</ul>
</li>
</ul>



<ul><li><tt>type</tt> (optional, default is <tt>2</tt>): the type of the collection to create. The following values for <tt>type</tt> are valid:
<ul><li><tt>2</tt>: document collection</li>
<li><tt>3</tt>: edges collection</li>
</ul>
</li>
</ul>






    > curl --data @- -X POST --dump - http://localhost:8529/_api/collection
    { "name" : "UnitTestsCollectionBasics" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": false,
      "isVolatile": false,
      "id": 179665369,
      "status": 3,
      "type" : 2,
      "error": false
    }
    
    > curl --data @- -X POST --dump - http://localhost:8529/_api/collection
    { "name" : "UnitTestsCollectionEdges", "type" : 3 }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionEdges",
      "code": 200,
      "waitForSync": false,
      "isVolatile": false,
      "id": 184354432,
      "status": 3,
      "type": 3,
      "error": false
    }




    > curl --data @- -X POST --dump - http://localhost:8529/_api/collection
    { "name" : "users", "keyOptions" : { "type" : "autoincrement", "increment" : 5, "allowUserKeys" : true } }
    
    HTTP/1.1 200 OK
    location: /_api/collection/users
    content-type: application/json; charset=utf-8
    
    {
      "name" : "users", 
      "waitForSync" : false,
      "isVolatile" : false,
      "isSystem" : false,
      "status" : 3,
      "type" : 2,
      "error" : false,
      "code": 200
    }
 



<a name="1HttpCollectionDelete"></a>
 <tt>DELETE /_api/collection/{collection-name}</tt> - deletes a collection



collection-name (string,required)

 Deletes a collection identified by <tt>collection-name</tt>.

If the collection was successfully deleted then, an object is returned with the following attributes:


<ul><li><tt>error</tt>: <tt>false</tt></li>
</ul>



<ul><li><tt>id</tt>: The identifier of the deleted collection.</li>
</ul>




 If the <tt>collection-name</tt> is missing, then a <tt>HTTP 400</tt> is returned.

 If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.



Using an identifier:



    > curl -X DELETE --dump - http://localhost:8529/_api/collection/101711425
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "id": 101711425,
      "error": false
    }


Using a name:



    > curl -X DELETE --dump - http://localhost:8529/_api/collection/UnitTestsCollectionBasics
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "code": 200,
      "id": 103022145,
      "error": false
    }
 



<a name="1HttpCollectionTruncate"></a>
 <tt>PUT /_api/collection/{collection-name}/truncate</tt> - truncates a collection



collection-name (string,required)

 Removes all documents from the collection, but leaves the indexes intact.





    > curl -X PUT --dump - http://localhost:8529/_api/collection/56478340/truncate
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 56478340,
      "status": 3,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionReading"></a>

### Getting Information about a Collection 

<a name="1HttpCollectionRead"></a>
 <tt>GET /_api/collection/{collection-name}</tt> - reads a collection



collection-name (string,required)

 The result is an object describing the collection with the following attributes:


<ul><li><tt>id</tt>: The identifier of the collection.</li>
</ul>



<ul><li><tt>name</tt>: The name of the collection.</li>
</ul>



<ul><li><tt>status</tt>: The status of the collection as number.
<ul><li>1: new born collection</li>
<li>2: unloaded</li>
<li>3: loaded</li>
<li>4: in the process of being unloaded</li>
<li>5: deleted</li>
</ul>
</li>
</ul>


Every other status indicates a corrupted collection.


<ul><li><tt>type</tt>: The type of the collection as number.
<ul><li>2: document collection (normal case)</li>
<li>3: edges collection</li>
</ul>
</li>
</ul>




 If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned. 



<a name="1HttpCollectionReadProperties"></a>
 <tt>GET /_api/collection/{collection-name}/properties</tt> - reads a collection with properties



collection-name (string,required)

 In addition to the above, the result will always contain the <tt>waitForSync</tt>, <tt>journalSize</tt>, and <tt>isVolatile</tt> properties. This is achieved by forcing a load of the underlying collection.


<ul><li><tt>waitForSync</tt>: If <tt>true</tt> then creating or changing a document will wait until the data has been synchronised to disk.</li>
</ul>



<ul><li><tt>journalSize</tt>: The maximal size of a journal / datafile.</li>
</ul>



<ul><li><tt>isVolatile</tt>: If <tt>true</tt> then the collection data will be kept in memory only and ArangoDB will not write or sync the data to disk.</li>
</ul>




 If the <tt>collection-name</tt> is missing, then a <tt>HTTP 400</tt> is returned.

 If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.



Using an identifier:



    > curl -X GET --dump - http://localhost:8529/_api/collection/73482
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 73482,
      "status": 3,
      "type": 2,
      "error": false
    }


Using a name:



    > curl -X GET --dump - http://localhost:8529/_api/collection/UnitTestsCollectionBasics
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 73482,
      "status": 3,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionReadCount"></a>
 <tt>GET /_api/collection/{collection-name}/count</tt> - reads a collection with count



collection-name (string,required)

 In addition to the above, the result also contains the number of documents. Note that this will always load the collection into memory.


<ul><li><tt>count</tt>: The number of documents inside the collection.</li>
</ul>




 If the <tt>collection-name</tt> is missing, then a <tt>HTTP 400</tt> is returned.

 If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.



Using an identifier and requesting the number of documents:



    > curl -X GET --dump - http://localhost:8529/_api/collection/73482/count
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "isVolatile": false,
      "id": 73482,
      "journalSize": 33554432,
      "count": 0,
      "status": 3,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionReadFigures"></a>
 <tt>GET /_api/collection/{collection-name}/figures</tt> - reads a collection with stats



collection-name (string,required)

 In addition to the above, the result also contains the number of documents and additional statistical information about the collection. Note that this will always load the collection into memory.


<ul><li><tt>count</tt>: The number of documents inside the collection.</li>
</ul>



<ul><li><tt>figures.alive.count</tt>: The number of living documents.</li>
</ul>



<ul><li><tt>figures.alive.size</tt>: The total size in bytes used by all living documents.</li>
</ul>



<ul><li><tt>figures.dead.count</tt>: The number of dead documents.</li>
</ul>



<ul><li><tt>figures.dead.size</tt>: The total size in bytes used by all dead documents.</li>
</ul>



<ul><li><tt>figures.dead.deletion</tt>: The total number of deletion markers.</li>
</ul>



<ul><li><tt>figures.datafiles.count</tt>: The number of active datafiles.</li>
<li><tt>figures.datafiles.fileSize</tt>: The total filesize of datafiles.</li>
</ul>



<ul><li><tt>figures.journals.count</tt>: The number of journal files.</li>
<li><tt>figures.journals.fileSize</tt>: The total filesize of journal files.</li>
</ul>



<ul><li><tt>figures.shapes.count</tt>: The total number of shapes used in the collection (this includes shapes that are not in use anymore)</li>
</ul>



<ul><li><tt>figures.attributes.count</tt>: The total number of attributes used in the collection (this includes attributes that are not in use anymore)</li>
</ul>



<ul><li><tt>journalSize</tt>: The maximal size of the journal in bytes.</li>
</ul>


Note: the filesizes of shapes and compactor files are not reported.



 If the <tt>collection-name</tt> is missing, then a <tt>HTTP 400</tt> is returned.

 If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.



Using an identifier and requesting the figures of the collection:



    > curl -X GET --dump - http://localhost:8529/_api/collection/73482/figures
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "figures": {
        "datafiles": {
          "count": 0,
          "fileSize": 0
        },
        "journals": {
          "count": 0,
          "fileSize": 33554432 
        },
        "alive": {
          "size": 0,
          "count": 0
        },
        "dead": {
          "size": 2384,
          "count": 149
        },
        "shapes": {
          "count": 59
        },
      },
      "waitForSync": true,
      "isVolatile": false,
      "id": 73482,
      "journalSize": 134217728,
      "count": 0,
      "status": 3,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionReadRevision"></a>
 <tt>GET /_api/collection/{collection-name}/revision</tt> -  reads a collection with revision id 



collection-name (string,required)

 In addition to the above, the result will also contain the collection's revision id. The revision id is a server-generated string that clients can use to check whether data in a collection has changed since the last revision check.


<ul><li><tt>revision</tt>: The collection revision id as a string.</li>
</ul>




 If the <tt>collection-name</tt> is missing, then a <tt>HTTP 400</tt> is returned.

 If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned. 



<a name="1HttpCollectionReadAll"></a>
 <tt>GET /_api/collection</tt> - reads all collections



excludeSystem (boolean,optional)

 Returns an object with an attribute <tt>collections</tt> containing a list of all collection descriptions. The same information is also available in the <tt>names</tt> as hash map with the collection names as keys.

By providing the optional URL parameter <tt>excludeSystem</tt> with a value of <tt>true</tt>, all system collections will be excluded from the response.



Return information about all collections:



    > curl -X GET --dump - http://localhost:8529/_api/collection
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "collections": [
        {
          "name": "employees",
          "id": 64091684,
          "status": 3,
          "type": 2
        },
        {
          "name": "units",
          "id": 63043108,
          "status": 3,
          "type": 2
        }
      ],
      "code": 200,
      "names": {
        "units": {
          "name": "units",
          "id": 63043108,
          "status": 3,
          "type": 2
        },
        "employees": {
          "name": "employees",
          "id": 64091684,
          "status": 3,
          "type": 2
        }
      },
      "error": false
    }
 



<a name="1HttpCollectionChanging"></a>

### Modifying a Collection 

<a name="1HttpCollectionLoad"></a>
 <tt>PUT /_api/collection/{collection-name}/load</tt> - loads a collection



collection-name (string,required)

 Loads a collection into memory. Returns the collection on success.

The request might optionally contain the following attribute:


<ul><li><tt>count</tt>: If set, this controls whether the return value should include the number of documents in the collection. Setting <tt>count</tt> to <tt>false</tt> may speed up loading a collection. The default value for <tt>count</tt> is <tt>true</tt>.</li>
</ul>


On success an object with the following attributes is returned:


<ul><li><tt>id</tt>: The identifier of the collection.</li>
</ul>



<ul><li><tt>name</tt>: The name of the collection.</li>
</ul>



<ul><li><tt>count</tt>: The number of documents inside the collection. This is only returned if the <tt>count</tt> input parameters is set to <tt>true</tt> or has not been specified.</li>
</ul>



<ul><li><tt>status</tt>: The status of the collection as number.</li>
</ul>



<ul><li><tt>type</tt>: The collection type. Valid types are:
<ul><li>2: document collection</li>
<li>3: edges collection</li>
</ul>
</li>
</ul>




 If the <tt>collection-name</tt> is missing, then a <tt>HTTP 400</tt> is returned.

 If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.





    > curl -X PUT --dump - http://localhost:8529/_api/collection/55144253/load
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 55144253,
      "count": 0,
      "status": 3,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionUnload"></a>
 <tt>PUT /_api/collection/{collection-name}/unload</tt> - unloads a collection



collection-name (string,required)

 Removes a collection from memory. This call does not delete any documents. You can use the collection afterwards; in which case it will be loaded into memory, again. On success an object with the following attributes is returned:


<ul><li><tt>id</tt>: The identifier of the collection.</li>
</ul>



<ul><li><tt>name</tt>: The name of the collection.</li>
</ul>



<ul><li><tt>status</tt>: The status of the collection as number.</li>
</ul>



<ul><li><tt>type</tt>: The collection type. Valid types are:
<ul><li>2: document collection</li>
<li>3: edges collection</li>
</ul>
</li>
</ul>




 If the <tt>collection-name</tt> is missing, then a <tt>HTTP 400</tt> is returned.

 If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.





    > curl -X PUT --dump - http://localhost:8529/_api/collection/57765693/unload
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 57765693,
      "status": 4,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionProperties"></a>
 <tt>PUT /_api/collection/{collection-name}/properties</tt> - changes the properties of a collection



collection-name (string,required)

 Changes the properties of a collection. Expects an object with the attribute(s)


<ul><li><tt>waitForSync</tt>: If <tt>true</tt> then creating or changing a document will wait until the data has been synchronised to disk.</li>
</ul>



<ul><li><tt>journalSize</tt>: Size (in bytes) for new journal files that are created for the collection.</li>
</ul>


If returns an object with the attributes


<ul><li><tt>id</tt>: The identifier of the collection.</li>
</ul>



<ul><li><tt>name</tt>: The name of the collection.</li>
</ul>



<ul><li><tt>waitForSync</tt>: The new value.</li>
</ul>



<ul><li><tt>journalSize</tt>: The new value.</li>
</ul>



<ul><li><tt>status</tt>: The status of the collection as number.</li>
</ul>



<ul><li><tt>type</tt>: The collection type. Valid types are:
<ul><li>2: document collection</li>
<li>3: edges collection</li>
</ul>
</li>
</ul>


Note: some other collection properties, such as <tt>type</tt> or <tt>isVolatile</tt> cannot be changed once the collection is created.





    > curl --data @- -X PUT --dump - http://localhost:8529/_api/collection/70109828/properties
    { "waitForSync" : true }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "isVolatile": false,
      "id": 70109828,
      "journalSize": 134217728,
      "status": 3,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionRename"></a>
 <tt>PUT /_api/collection/{collection-name}/rename</tt> - renames a collection



collection-name (string,required)

 Renames a collection. Expects an object with the attribute(s)


<ul><li><tt>name</tt>: The new name.</li>
</ul>


If returns an object with the attributes


<ul><li><tt>id</tt>: The identifier of the collection.</li>
</ul>



<ul><li><tt>name</tt>: The new name of the collection.</li>
</ul>



<ul><li><tt>status</tt>: The status of the collection as number.</li>
</ul>



<ul><li><tt>type</tt>: The collection type. Valid types are:
<ul><li>2: document collection</li>
<li>3: edges collection</li>
</ul>
</li>
</ul>






    > curl --data @- -X PUT --dump - http://localhost:8529/_api/collection/59230852/rename
    { "name" : "UnitTestsCollectionBasics2" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics2",
      "code": 200,
      "id": 59230852,
      "status": 3,
      "type": 2,
      "error": false
    }
 

 


