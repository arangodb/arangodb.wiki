# HTTP Interface for System Administration

<hr>

<ol><li>
<a href="RestSystem#wiki-1RestSystemCollections">GET
/\_system/collections</a>
</li><li>
<a href="RestSystem#wiki-1RestSystemCollectionLoad">GET
/\_system/collection/load</a>
</li><li>
<a href="RestSystem#wiki-1RestSystemCollectionInfo">GET
/\_system/collection/info</a>
</li><li>
<a href="RestSystem#wiki-1RestSystemCollectionIndexes">GET
/\_system/collection/indexes</a>
</li></ol>



<hr>



<a name="1RestSystemCollections"></a> <b>GET /\_system/collections</b>

Returns information about all collections of the database. The returned
array contains the following entries.

<ul><li>
path: The server directory containing the database.
</li><li>
collections : An associative array of all collections.
</li></ul>


An entry of collections is again an associative array containing the
following entries.

<ul><li>
name: The name of the collection.
</li><li>
status: The status of the collection. 1 = new born, 2 = unloaded, 3 =
loaded, 4 = corrupted.
</li></ul>


    > curl -X GET --dump - http://localhost:8530/_system/collections
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 533

    {
      "path" : "/tmp/vocbase/",
      "collections" : {
        "geo" : {"id" : 162972,"name" : "geo", "status" : 2, "figures" : {}},
        "examples" : {"id" : 9496015, "name" : "examples", "status" : 3, "figures" : {
          "numberDatafiles" : 2,
          "numberAlive" : 37,
          "numberDead" : 7,
          "sizeAlive" : 1120,
          "sizeDead" : 88,
          "numberDeletion" : 1}},
        "five" : {"id" : 15090658, "name" : "five", "status" : 2, "figures" : {}}
      }
    }

<a name="1RestSystemCollectionLoad"></a> <b>GET
/\_system/collection/load?collection=<em>identifier</em></b>

Loads a collection into memory.

<a name="1RestSystemCollectionInfo"></a> <b>GET
/\_system/collection/info?collection=<em>identifier</em></b>

Returns information about a collection

    > curl -X GET --dump - http://localhost:8530/_system/collection/info?collection=9496015
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 157

    {"id" : 9496015, "name" : "examples", "status" : 3, "figures" : {
      "numberDatafiles" : 2, 
      "numberAlive" : 37, 
      "numberDead" : 7, 
      "sizeAlive" : 1120, 
      "sizeDead" : 88, 
      "numberDeletion" : 1}}

<a name="1RestSystemCollectionIndexes"></a> <b>GET
/\_system/collection/indexes?collection=<em>identifier</em></b>

Returns information about all indexes of a collection of the database.
