# HTTP Interface for Collections

This is an introduction to AvocadoDB's Http interface for collections.

<hr>

 <ol><li><a href="HttpCollection#wiki-1HttpCollectionIntro">Collections</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionResource">Address of a Collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionHttp">Working with Collections using HTTP</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionConstructor">Creating and Deleting Collections</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionCreate">POST /_api/collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionDelete">DELETE /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionTruncate">PUT /_api/collection/collection-identifier/truncate</a> </li></ol>
</li><li><a href="HttpCollection#wiki-1HttpCollectionReading">Getting Information about a Collection</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/properties</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/count</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/figures</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionReadAll">GET /_api/collection/</a> </li></ol>
</li><li><a href="HttpCollection#wiki-1HttpCollectionChanging">Modifying a Collection</a> <ol><li><a href="HttpCollection#wiki-1HttpCollectionLoad">PUT /_api/collection/collection-identifier/load</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionUnload">PUT /_api/collection/collection-identifier/unload</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionProperties">PUT /_api/collection/collection-identifier/properties</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRename">PUT /_api/collection/collection-identifier/rename</a> </li></ol>
</li></ol>



  </li></ol>



 <hr>



<a name="1HttpCollectionIntro"></a>

## Collections

<b>Collection</b>: A collection consists of documents. It is uniquely identified by it's collection identifier. It also has a unique name. 




<b>Collection Identifier</b>: A collection identifier identifies a collection in a database. It is an integer and is unique within the database. 




<b>Collection Name</b>: A collection name identifies a collection in a database. It is an string and is unique within the database. Unlike the collection identifier it is supplied by the creator of the collection. The collection name can consist of letters, digits and the characters <tt>_</tt> and <tt>-</tt>. However, the first character must be a letter. 




The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (POST, GET, PUT, DELETE).

<a name="1HttpCollectionResource"></a>

## Address of a Collection

All collections in AvocadoDB have an unique identifier. This collection identifier identifies a collection and is managed by AvocadoDB. All collections are found under the URI

<tt>[http://](http://)<em>server</em>:<em>port</em>/_api/collection/<em>collection-identifier</em></tt>

For example: Assume that the collection identifier is <tt>7254820</tt>, then the URL of that collection is:

<tt>[http://localhost:8529/_api/collection/7254820](http://localhost:8529/_api/collection/7254820)</tt>

<a name="1HttpCollectionHttp"></a>

## Working with Collections using HTTP

<a name="1HttpCollectionConstructor"></a>

### Creating and Deleting Collections

<a name="1HttpCollectionCreate"></a>
<b>POST /_api/collection</b>

Creates an new collection with a given name. The request must contain an object with the following attributes.

<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>waitForSync</tt> (optional, default: false): If <tt>true</tt> then the data is synchronised to disk before returning from a create or update of an document.</li></ul>


<ul><li><tt>journalSize</tt> (optional, default is a <a href="CommandLineAvocado">configuration parameter</a>): The maximal size of a journal or datafile. Note that this also limits the maximal size of a single object. Must be at least 1MB.</li></ul>


<ul><li><tt>isSystem</tt> (optional, default is <tt>false</tt>): If true, create a system collection. In this case <em>collection-name</em> should start with an underscore.</li></ul>


<b>Examples</b>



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
      "error": false
    }


<b>POST /_api/collection</b>

Creates an new collection with a given name. The request must contain an object with the following attributes.

<tt>name</tt>: The name of the collection.

<tt>waitForSync</tt> (optional, default: false): If <tt>true</tt> then the data is synchronised to disk before returning from a create or update of an document.

<b>Examples</b>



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
      "error": false
    }
 


 <hr>



<a name="1HttpCollectionDelete"></a>
<b>DELETE /_api/collection/<em>collection-identifier</em></b>

Deletes a collection identified by <em>collection-identified</em>.

If the collection was successfully deleted then, an object is returned with the following attributes:

<ul><li><tt>error</tt>: <tt>false</tt></li></ul>


<ul><li><tt>id</tt>: The identifier of the deleted collection.</li></ul>


If the <em>collection-identifier</em> is missing, then a <tt>HTTP 400</tt> is returned. If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier.

<b>Examples</b>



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


<b>DELETE /_api/collection/<em>collection-identifier</em></b>

Deletes a collection identified by <em>collection-identified</em>.

If the collection was successfully deleted then, an object is returned with the following attributes:

<tt>error</tt>: <tt>false</tt>

<tt>id</tt>: The identifier of the deleted collection.

If the <em>collection-identifier</em> is missing, then a <tt>HTTP 400</tt> is returned. If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier.

<b>Examples</b>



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
 


 <hr>



<a name="1HttpCollectionTruncate"></a>
<b>PUT /_api/collection/<em>collection-identifier</em>/truncate</b>

Removes all documents from the collection, but leaves the indexes intact.

<b>Examples</b>



    > curl -X PUT --dump - http://localhost:8529/_api/collection/56478340/truncate
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 56478340,
      "status": 3,
      "error": false
    }
 


 <hr>



<a name="1HttpCollectionReading"></a>

### Getting Information about a Collection

<a name="1HttpCollectionRead"></a>
<b>GET /_api/collection/<em>collection-identifier</em></b>

The result is an objects describing the collection with the following attributes:

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>status</tt>: The status of the collection as number.<ul><li>1: new born collection</li><li>2: unloaded</li><li>3: loaded</li><li>4: in the process of being unloaded</li><li>5: deleted</li></ul>
</li></ul>


Every other status indicates a corrupted collection.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier. In this case the response will contain a field "Location" which contains the correct location.

<b>GET /_api/collection/<em>collection-identifier</em>/properties</b>

Deprecated
<b>GET /_api/collection/<em>collection-identifier</em>/parameter</b>



In addition to the above, the result will always contain the <tt>waitForSync</tt> and the <tt>journalSize</tt> properties. This is achieved by forcing a load of the underlying collection.

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> then creating or changing a document will wait until the data has been synchronised to disk.</li></ul>


<ul><li><tt>journalSize</tt>: The maximal size of a journal / datafile.</li></ul>


<b>GET /_api/collection/<em>collection-identifier</em>/count</b>

In addition to the above, the result also contains the number of documents. Note that this will always load the collection into memory.

<ul><li><tt>count</tt>: The number of documents inside the collection.</li></ul>


<b>GET /_api/collection/<em>collection-identifier</em>/figures</b>

In addition to the above, the result also contains the number of documents and additional statistical information about the collection. Note that this will always load the collection into memory.

<ul><li><tt>count</tt>: The number of documents inside the collection.</li></ul>


<ul><li><tt>figures.alive.count</tt>: The number of living documents.</li></ul>


<ul><li><tt>figures.alive.size</tt>: The total size in bytes used by all living documents.</li></ul>


<ul><li><tt>figures.dead.count</tt>: The number of dead documents.</li></ul>


<ul><li><tt>figures.dead.size</tt>: The total size in bytes used by all dead documents.</li></ul>


<ul><li><tt>figures.dead.deletion</tt>: The total number of deletion markers.</li></ul>


<ul><li><tt>figures.datafiles.count</tt>: The number of active datafiles.</li></ul>


<ul><li><tt>journalSize</tt>: The maximal size of the journal in bytes.</li></ul>


<b>Examples</b>



Using an identifier:

    > curl -X GET --dump - http://localhost:8529/_api/collection/73482
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "id": 73482,
      "status": 3,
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
      "waitForSync": true,
      "id": 73482,
      "status": 3,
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
      "count": 0,
      "status": 3,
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
          "count": 1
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
      "error": false
    }


<b>GET /_api/collection/<em>collection-identifier</em></b>

The result is an objects describing the collection with the following attributes:

<tt>id</tt>: The identifier of the collection.

<tt>name</tt>: The name of the collection.

<tt>waitForSync</tt>: If <tt>true</tt> then creating or changing a document will wait until the data has been synchronised to disk.

<tt>status</tt>: The status of the collection as number.

<ul><li>1: new born collection</li><li>2: unloaded</li><li>3: loaded</li><li>5: deleted</li><li>6: in the process of being unloaded</li></ul>


Every other status indicates a corrupted collection.

If the <em>collection-identifier</em> is missing, then a <tt>HTTP 400</tt> is returned. If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier. In this case the response will contain a field "Location" which contains the correct location.

<b>GET /_api/collection/<em>collection-identifier</em>/count</b>

In addition to the above, the result also contains the number of documents. Note that this will always load the collection into memory.

<tt>count</tt>: The number of documents inside the collection.

<b>GET /_api/collection/<em>collection-identifier</em>/figures</b>

In addition to the above, the result also contains the number of documents and additional statistical information about the collection. Note that this will always load the collection into memory.

<tt>count</tt>: The number of documents inside the collection.

<tt>figures.alive.count</tt>: The number of living documents.

<tt>figures.alive.size</tt>: The total size in bytes used by all living documents.

<tt>figures.dead.count</tt>: The number of dead documents.

<tt>figures.dead.size</tt>: The total size in bytes used by all dead documents.

<tt>figures.datafile.count</tt>: The number of active datafiles.

<tt>journalSize</tt>: The maximal size of the journal in bytes.

<b>Examples</b>



Using an identifier:

    > curl -X GET --dump - http://localhost:8529/_api/collection/73482
    
    HTTP/1.1 200 OK
    content-type: application/json
    location: /_api/collection/73482
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "waitForSync": true,
      "id": 73482,
      "status": 3,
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
      "waitForSync": true,
      "id": 73482,
      "status": 3,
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
      "count": 0,
      "status": 3,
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
          "count": 1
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
      "error": false
    }
 


 <hr>



<a name="1HttpCollectionReadAll"></a>
<b>GET /_api/collection</b>

Returns an object with an attribute <tt>collections</tt> containing a list of all collection descriptions. The same information is also available in the <tt>names</tt> as hash map with the collection names as keys.

<b>Examples</b>



Return information about all collections:

    > curl -X GET --dump - http://localhost:8529/_api/collection
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "collections": [
        {
          "name": "employees",
          "waitForSync": true,
          "id": 64091684,
          "status": 3
        },
        {
          "name": "units",
          "waitForSync": true,
          "id": 63043108,
          "status": 3
        }
      ],
      "code": 200,
      "names": {
        "units": {
          "name": "units",
          "waitForSync": true,
          "id": 63043108,
          "status": 3
        },
        "employees": {
          "name": "employees",
          "waitForSync": true,
          "id": 64091684,
          "status": 3
        }
      },
      "error": false
    }
 


 <hr>



<a name="1HttpCollectionChanging"></a>

### Modifying a Collection

<a name="1HttpCollectionLoad"></a>
<b>PUT /_api/collection/<em>collection-identifier</em>/load</b>

Loads a collection into memory. On success an object with the following

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>count</tt>: The number of documents inside the collection.</li></ul>


<ul><li><tt>status</tt>: The status of the collection as number.</li></ul>


If the <em>collection-identifier</em> is missing, then a <tt>HTTP 400</tt> is returned. If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned.

It is possible to specify a name instead of an identifier.

<b>Examples</b>



    > curl -X PUT --dump - http://localhost:8529/_api/collection/55144253/load
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 55144253,
      "count": 0,
      "status": 3,
      "error": false
    }
 


 <hr>



<a name="1HttpCollectionUnload"></a>
<b>PUT /_api/collection/<em>collection-identifier</em>/unload</b>

Removes a collection from memory. This call does not delete any documents. You can use the collection afterwards; in which case it will be loaded into memory, again. On success an object with the following

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>status</tt>: The status of the collection as number.</li></ul>


If the <em>collection-identifier</em> is missing, then a <tt>HTTP 400</tt> is returned. If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned.

<b>Examples</b>



    > curl -X PUT --dump - http://localhost:8529/_api/collection/57765693/unload
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics",
      "code": 200,
      "id": 57765693,
      "status": 4,
      "error": false
    }
 


 <hr>



<a name="1HttpCollectionProperties"></a>
<b>PUT /_api/collection/<em>collection-identifier</em>/properties</b>

Deprecated
<b>PUT /_api/collection/<em>collection-identifier</em>/parameter</b>



Changes the properties of a collection. Expects an object with the attribute(s)

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> then creating or changing a document will wait until the data has been synchronised to disk.</li></ul>


If returns an object with the attributes

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The name of the collection.</li></ul>


<ul><li><tt>waitForSync</tt>: The new value.</li></ul>


<b>Examples</b>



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
      "error": false
    }
 


 <hr>



<a name="1HttpCollectionRename"></a>
<b>PUT /_api/collection/<em>collection-identifier</em>/rename</b>

Renames a collection. Expects an object with the attribute(s)

<ul><li><tt>name</tt>: The new name.</li></ul>


If returns an object with the attributes

<ul><li><tt>id</tt>: The identifier of the collection.</li></ul>


<ul><li><tt>name</tt>: The new name of the collection.</li></ul>


<b>Examples</b>



    > curl --data @- -X PUT --dump - http://localhost:8529/_api/collection/59230852/rename
    { "name" : "UnitTestsCollectionBasics2" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "name": "UnitTestsCollectionBasics2",
      "code": 200,
      "id": 59230852,
      "status": 3,
      "error": false
    }
 


 


