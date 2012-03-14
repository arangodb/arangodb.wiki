# Over the Wire Protocol

<hr>

<ol><li>
Querying and Managing Documents
<ol><li>
Documents
<ol><li>
<a href="RestDocument#wiki-1RestCollectionCreate">POST
/collection/<var>collection-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionRead">GET
/collection/<var>collection-identifier</var>/<var>document-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionReadAll">GET
/collection/<var>collection-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionUpdate">PUT
/collection/<var>collection-identifier</var>/<var>document-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionDelete">DELETE
/collection/<var>collection-identifier</var>/<var>document-identifier</var></a>
</li><li>
<a href="RestDocument#wiki-1RestCollectionHead">HEAD
/collection/<var>collection-identifier</var>/<var>document-identifier</var></a>
</li></ol>
</li><li>
<a href="OTWP#wiki-1OTWPSimpleQueries">Simple Queries</a>
<ol><li>
<a href="OTWP#wiki-1OTWPSimpleQueriesAll">PUT /_api/simple/all</a>
</li><li>
<a href="OTWP#wiki-1OTWPSimpleQueriesByExample">PUT
/_api/simple/by-example</a>
</li><li>
<a href="OTWP#wiki-1OTWPSimpleQueriesNear">PUT /_api/simple/near</a>
</li><li>
<a href="OTWP#wiki-1OTWPSimpleQueriesWithin">PUT
/_api/simple/within</a>
</li></ol>
</li><li>
Queries and Cursors
<ol><li>
<a href="RestCursor#wiki-1RestCursorPost">POST /_api/cursor</a>
</li><li>
<a href="RestCursor#wiki-1RestCursorPut">PUT
/_api/cursor/<var>cursor-identifier</var></a>
</li><li>
<a href="RestCursor#wiki-1RestCursorDelete">DELETE
/_api/cursor/<var>cursor-identifier</var></a>
</li></ol>
</li></ol>
</li><li>
<a href="OTWP#wiki-1OTWPDatabase">Querying and Managing Collections</a>
<ol><li>
<a href="OTWP#wiki-1OTWPDatabaseCollections">GET
/_api/database/collections</a>
</li><li>
<a href="OTWP#wiki-1OTWPDatabaseCollection">GET
/_api/datebase/collection/<var>collection-identifier</var></a>
</li><li>
<a href="OTWP#wiki-1OTWPDatabaseCollectionCreate">POST
/_api/datebase/collection</a>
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
GET
/_admin/vocbase/collection/<em>collection-identifier</em>/index/<em>index-identifier</em>
</li><li>
DELETE
/_admin/vocbase/collection/<em>collection-identifier</em>/index/<em>index-identifier</em>
</li></ol>
</li></ol>



<hr>



<a name="1OTWPSimpleQueries"></a>
## Simple Queries

<a name="1OTWPSimpleQueriesAll"></a>
<hr>



<a name="1OTWPSimpleQueriesByExample"></a>
<hr>



<a name="1OTWPSimpleQueriesNear"></a>
<hr>



<a name="1OTWPSimpleQueriesWithin"></a>
<hr>



<a name="1OTWPDatabase"></a>
## Querying and Managing Collections

<a name="1OTWPDatabaseCollections"></a>
<hr>



<a name="1OTWPDatabaseCollection"></a>
<hr>



<a name="1OTWPDatabaseCollectionCreate"></a>
<hr>







