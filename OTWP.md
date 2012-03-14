# Over the Wire Protocol

<hr>

<ol><li>
Querying and Managing Documents
<ol><li><ol><li>
<a href="RestDocument#wiki-1RestCollectionCreate">POST
/collection/<var><collection-identifier></var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionRead">GET
/collection/<var><collection-identifier></var>/<var><document-identifier></var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionReadAll">GET
/collection/<var><collection-identifier></var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionUpdate">PUT
/collection/<var><collection-identifier></var>/<var><document-identifier></var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionDelete">DELETE
/collection/<var><collection-identifier></var>/<var><document-identifier></var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionHead">HEAD
/collection/<var><collection-identifier></var>/<var><document-identifier></var></a>
</li></ol>
</li><li>
Simple Queries
<ol><li>
PUT /_api/simple/all
</li><li>
PUT /_api/simple/near
</li><li>
PUT /_api/simple/within
</li><li>
PUT /_api/simple/geo
</li><li>
PUT /_api/simple/by-example
</li></ol>

POST /_api/key/collection-identifier/key1/key2/key3

X-Extended-Attributes: { name : "Hallo", age : 30 }

xyz

POST /_api/key/examples/Achim/Brandt => { key = "Achim/Brandt", value = "....", attributes : { name : "hallo", age: 30 } }

GET /_api/key/examples/Achim/Brandt => ...


</li><li>
Queries and Cursors
</li></ol>
</li><li>
Querying and Managing Collections
<ol><li>
GET /_api/database/collections
</li><li>
GET /_api/database/collection/<em>collection-identifier</em>
</li><li>
POST /_api/database/collection
</li></ol>
</li><li>
Administration
<ol><li>
GET /_admin/database/collection/<em>collection-identifier</em>
</li><li>
POST /_admin/database/collection/<em>collection-identifier</em>/index
</li><li>
GET /_admin/database/collection/<em>collection-identifier</em>/indexes
</li><li>
GET /_admin/database/collection/<em>collection-identifier</em>/index/<em>index-identifier</em>
</li><li>
DELETE /_admin/database/collection/<em>collection-identifier</em>/index/<em>index-identifier</em>
</li></ol>
</li></ol>



<hr>






