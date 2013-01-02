# HTTP Interface for Collections

This is an introduction to ArangoDB's Http interface for collections.

<ul><li><a href="HttpCollection">HTTP Interface for Collections</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionIntro">Collections</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionResource">Address of a Collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionHttp">Working with Collections using HTTP</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionConstructor">Creating and Deleting Collections</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionCreate">POST /_api/collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionDelete">DELETE /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionTruncate">PUT /_api/collection/collection-identifier/truncate</a> </li></ul>
</li><li><a href="HttpCollection#wiki-1HttpCollectionReading">Getting Information about a Collection</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/properties</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/count</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/figures</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionReadAll">GET /_api/collection/</a> </li></ul>
</li><li><a href="HttpCollection#wiki-1HttpCollectionChanging">Modifying a Collection</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionLoad">PUT /_api/collection/collection-identifier/load</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionUnload">PUT /_api/collection/collection-identifier/unload</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionProperties">PUT /_api/collection/collection-identifier/properties</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRename">PUT /_api/collection/collection-identifier/rename</a> </li></ul>
</li></ul>


  </li></ul>
</li></ul>


  

<a name="1HttpCollectionIntro"></a>

## Collections

 XMLMISSING Collection XMLMISSING : A collection consists of documents. It is uniquely identified by it's collection identifier. It also has a unique name. 



 XMLMISSING Collection Identifier XMLMISSING : A collection identifier identifies a collection in a database. It is an integer and is unique within the database. 



 XMLMISSING Collection Name XMLMISSING : A collection name identifies a collection in a database. It is an string and is unique within the database. Unlike the collection identifier it is supplied by the creator of the collection. The collection name can consist of letters, digits and the characters <tt>_</tt> (underscore) and <tt>-</tt> (dash). Please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a> for more information on valid collection names. 



The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (POST, GET, PUT, DELETE).

<a name="1HttpCollectionResource"></a>

## Address of a Collection

All collections in ArangoDB have an unique identifier. This collection identifier identifies a collection and is managed by ArangoDB. All collections are found under the URI

<tt>[http://server:port/_api/collection/collection-identifier](http://server:port/_api/collection/collection-identifier)</tt>

For example: Assume that the collection identifier is <tt>7254820</tt>, then the URL of that collection is:

<tt>[http://localhost:8529/_api/collection/7254820](http://localhost:8529/_api/collection/7254820)</tt>

<a name="1HttpCollectionHttp"></a>

## Working with Collections using HTTP

<a name="1HttpCollectionConstructor"></a>

### Creating and Deleting Collections

<a name="1HttpCollectionCreate"></a>
 XMLMISSING POST /_api/collection XMLMISSING creates a collection XMLMISSING 

 XMLMISSING POST /_api/collection XMLMISSING 

Creates an new collection with a given name. The request must contain an object with the following attributes.

<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>waitForSync</tt> (optional, default: false): If <tt>true</tt> then the data is synchronised to disk before returning from a create or update of an document.</li></ul>


<ul><li><tt>journalSize</tt> (optional, default is a <a href="CommandLine#wiki-1CommandLineArango">configuration parameter</a>): The maximal size of a journal or datafile. Note that this also limits the maximal size of a single object. Must be at least 1MB.</li></ul>


<ul><li><tt>isSystem</tt> (optional, default is <tt>false</tt>): If true, create a system collection. In this case  XMLMISSING collection-name XMLMISSING  should start with an underscore. End users should normally create non-system collections only. API implementors may be required to create system collections in very special occasions, but normally a regular collection will do.</li></ul>


<ul><li><tt>type</tt> (optional, default is <tt>2</tt>): the type of the collection to create. The following values for  XMLMISSING type XMLMISSING  are valid:<ul><li><tt>2</tt>: document collection</li><li><tt>3</tt>: edges collection</li></ul>
</li></ul>




    > curl --data @- -X POST --dump - http://localhost:8529/_api/collection
    { "name" : "UnitTestsCollectionBasics" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/179665369
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": false,
      "id": 179665369,
      "status": 3,
      "type" : 2,
      "error": false
    }
    
    > curl --data @- -X POST --dump - http://localhost:8529/_api/collection
    { "name" : "UnitTestsCollectionEdges", "type" : 3 }
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/184354432
    
    {
      "name": "UnitTestsCollectionEdges",
      "code": 200,
      "waitForSync": false,
      "id": 184354432,
      "status": 3,
      "type": 3,
      "error": false
    }
 



<a name="1HttpCollectionDelete"></a>
 XMLMISSING DELETE /_api/collection XMLMISSING deletes a collection XMLMISSING 

 XMLMISSING DELETE /_api/collection/ XMLMISSING collection-identifier XMLMISSING  XMLMISSING 

Deletes a collection identified by  XMLMISSING collection-identified XMLMISSING .

If the collection was successfully deleted then, an object is returned with the following attributes:

<ul><li><tt>error</tt>: <tt>false</tt></li></ul>


<ul><li><tt>id</tt>: The identifier of the deleted collection.</li></ul>


If the  XMLMISSING collection-identifier XMLMISSING  is missing, then a <tt>HTTP 400</tt> is returned. If the  XMLMISSING collection-identifier XMLMISSING  is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier.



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
 XMLMISSING PUT /_api/collection/.../truncate XMLMISSING truncates a collection XMLMISSING 

 XMLMISSING PUT /_api/collection/ XMLMISSING collection-identifier XMLMISSING /truncate XMLMISSING 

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
 XMLMISSING GET /_api/collection XMLMISSING reads a collection XMLMISSING 

 XMLMISSING GET /_api/collection/ XMLMISSING collection-identifier XMLMISSING  XMLMISSING 

The result is an objects describing the collection with the following attributes:

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>status</tt>: The status of the collection as number.<ul><li>1: new born collection</li><li>2: unloaded</li><li>3: loaded</li><li>4: in the process of being unloaded</li><li>5: deleted</li></ul>
</li></ul>


Every other status indicates a corrupted collection.

<ul><li><tt>type</tt>: The type of the collection as number.<ul><li>2: document collection (normal case)</li><li>3: edges collection</li></ul>
</li></ul>


If the  XMLMISSING collection-identifier XMLMISSING  is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier. In this case the response will contain a field "Location" which contains the correct location.

 XMLMISSING GET /_api/collection/ XMLMISSING collection-identifier XMLMISSING /properties XMLMISSING 

In addition to the above, the result will always contain the <tt>waitForSync</tt> and the <tt>journalSize</tt> properties. This is achieved by forcing a load of the underlying collection.

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> then creating or changing a document will wait until the data has been synchronised to disk.</li></ul>


<ul><li><tt>journalSize</tt>: The maximal size of a journal / datafile.</li></ul>


 XMLMISSING GET /_api/collection/ XMLMISSING collection-identifier XMLMISSING /count XMLMISSING 

In addition to the above, the result also contains the number of documents. Note that this will always load the collection into memory.

<ul><li><tt>count</tt>: The number of documents inside the collection.</li></ul>


 XMLMISSING GET /_api/collection/ XMLMISSING collection-identifier XMLMISSING /figures XMLMISSING 

In addition to the above, the result also contains the number of documents and additional statistical information about the collection. Note that this will always load the collection into memory.

<ul><li><tt>count</tt>: The number of documents inside the collection.</li></ul>


<ul><li><tt>figures.alive.count</tt>: The number of living documents.</li></ul>


<ul><li><tt>figures.alive.size</tt>: The total size in bytes used by all living documents.</li></ul>


<ul><li><tt>figures.dead.count</tt>: The number of dead documents.</li></ul>


<ul><li><tt>figures.dead.size</tt>: The total size in bytes used by all dead documents.</li></ul>


<ul><li><tt>figures.dead.deletion</tt>: The total number of deletion markers.</li></ul>


<ul><li><tt>figures.datafiles.count</tt>: The number of active datafiles.</li><li><tt>figures.datafiles.fileSize</tt>: The total filesize of datafiles.</li></ul>


<ul><li><tt>figures.journals.count</tt>: The number of journal files.</li><li><tt>figures.journals.fileSize</tt>: The total filesize of journal files.</li></ul>


<ul><li><tt>journalSize</tt>: The maximal size of the journal in bytes.</li></ul>


Note: the filesizes of shapes and compactor files are not reported.



Using an identifier:

    > curl -X GET --dump - http://localhost:8529/_api/collection/73482
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482
    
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
    location: /_api/collection/73482
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 73482,
      "status": 3,
      "type": 2,
      "error": false
    }


Using an identifier and requesting the number of documents:

    > curl -X GET --dump - http://localhost:8529/_api/collection/73482/count
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482/count
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "id": 73482,
      "journalSize": 33554432,
      "count": 0,
      "status": 3,
      "type": 2,
      "error": false
    }


Using an identifier and requesting the figures of the collection:

    > curl -X GET --dump - http://localhost:8529/_api/collection/73482/figures
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482/figures
    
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
        }
      },
      "waitForSync": true,
      "id": 73482,
      "journalSize": 134217728,
      "count": 0,
      "status": 3,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionReadAll"></a>
 XMLMISSING GET /_api/collection XMLMISSING reads all collections XMLMISSING 

 XMLMISSING GET /_api/collection XMLMISSING 

Returns an object with an attribute <tt>collections</tt> containing a list of all collection descriptions. The same information is also available in the <tt>names</tt> as hash map with the collection names as keys.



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
 XMLMISSING PUT /_api/collection/.../load XMLMISSING loads a collection XMLMISSING 

 XMLMISSING PUT /_api/collection/ XMLMISSING collection-identifier XMLMISSING /load XMLMISSING 

Loads a collection into memory. On success an object with the following attributes is returned:

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>count</tt>: The number of documents inside the collection.</li></ul>


<ul><li><tt>status</tt>: The status of the collection as number.</li></ul>


<ul><li><tt>type</tt>: The collection type. Valid types are:<ul><li>2: document collection</li><li>3: edges collection</li></ul>
</li></ul>


If the  XMLMISSING collection-identifier XMLMISSING  is missing, then a <tt>HTTP 400</tt> is returned. If the  XMLMISSING collection-identifier XMLMISSING  is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier.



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
 XMLMISSING PUT /_api/collection/.../unload XMLMISSING unloads a collection XMLMISSING 

 XMLMISSING PUT /_api/collection/ XMLMISSING collection-identifier XMLMISSING /unload XMLMISSING 

Removes a collection from memory. This call does not delete any documents. You can use the collection afterwards; in which case it will be loaded into memory, again. On success an object with the following attributes is returned:

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>status</tt>: The status of the collection as number.</li></ul>


<ul><li><tt>type</tt>: The collection type. Valid types are:<ul><li>2: document collection</li><li>3: edges collection</li></ul>
</li></ul>


If the  XMLMISSING collection-identifier XMLMISSING  is missing, then a <tt>HTTP 400</tt> is returned. If the  XMLMISSING collection-identifier XMLMISSING  is unknown, then a <tt>HTTP 404</tt> is returned.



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
 XMLMISSING PUT /_api/collection/.../properties XMLMISSING changes the properties of a collection XMLMISSING 

 XMLMISSING PUT /_api/collection/ XMLMISSING collection-identifier XMLMISSING /properties XMLMISSING 

Changes the properties of a collection. Expects an object with the attribute(s)

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> then creating or changing a document will wait until the data has been synchronised to disk.</li></ul>


If returns an object with the attributes

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>waitForSync</tt>: The new value.</li></ul>


<ul><li><tt>status</tt>: The status of the collection as number.</li></ul>


<ul><li><tt>type</tt>: The collection type. Valid types are:<ul><li>2: document collection</li><li>3: edges collection</li></ul>
</li></ul>




    > curl --data @- -X PUT --dump - http://localhost:8529/_api/collection/70109828/properties
    { "waitForSync" : true }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "id": 70109828,
      "journalSize": 134217728,
      "status": 3,
      "type": 2,
      "error": false
    }
 



<a name="1HttpCollectionRename"></a>
 XMLMISSING PUT /_api/collection/.../rename XMLMISSING renames a collection XMLMISSING 

 XMLMISSING PUT /_api/collection/ XMLMISSING collection-identifier XMLMISSING /rename XMLMISSING 

Renames a collection. Expects an object with the attribute(s)

<ul><li><tt>name</tt>: The new name.</li></ul>


If returns an object with the attributes

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The new name of the collection.</li></ul>


<ul><li><tt>status</tt>: The status of the collection as number.</li></ul>


<ul><li><tt>type</tt>: The collection type. Valid types are:<ul><li>2: document collection</li><li>3: edges collection</li></ul>
</li></ul>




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
 

 


