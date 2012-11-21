# ArangoDB's Reference Manual for API Implementors (1.1.beta2)

<ul><li>REST Interface <ul><li><a href="RestDocument">REST Interface for Documents</a> <ul><li><a href="RestDocument#wiki-1RestDocumentIntro">Documents, Identifiers, Handles</a> </li><li><a href="RestDocument#wiki-1RestDocumentResource">Address and ETag of an Document</a> </li><li><a href="RestDocument#wiki-1RestDocumentHttp">Working with Documents using REST</a> <ul><li><a href="RestDocument#wiki-1RestDocumentRead">GET /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentCreate">POST /_api/document?collection=collection-identifier</a> </li><li><a href="RestDocument#wiki-1RestDocumentReplace">PUT /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentUpdate">PATCH /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentDelete">DELETE /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentHead">HEAD /_api/document/document-handle</a> </li><li><a href="RestDocument#wiki-1RestDocumentReadAll">GET /_api/document?collection=collection-identifier</a> </li></ul>


  </li></ul>
</li></ul>


 <ul><li><a href="RestEdge">REST Interface for Edges</a> <ul><li><a href="RestEdge#wiki-1RestEdgeIntro">Documents, Identifiers, Handles</a> </li><li><a href="RestEdge#wiki-1RestEdgeResource">Address and ETag of an Edge</a> </li><li><a href="RestEdge#wiki-1RestEdgeHttp">Working with Edges using REST</a> <ul><li><a href="RestEdge#wiki-1RestEdgeRead">GET /_api/edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeCreate">POST /_api/edge?collection=collection-identifier&from=from-handle&to=to-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeUpdate">PUT /_api/edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeDelete">DELETE /_api/edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeHead">HEAD /_api/edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeEdges">GET /_api/edges/collection-identifier?vertex=vertex-handle&directory=direction</a> </li></ul>


  </li></ul>
</li></ul>


  </li><li>Light-Weight HTTP for Queries and Cursors <ul><li><a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> <ul><li><a href="HttpCursor#wiki-1HttpCursorResults">Retrieving query results</a> <ul><li><a href="HttpCursor#wiki-1HttpCursorResultsSingle">Single roundtrip</a> </li><li><a href="HttpCursor#wiki-1HttpCursorResultsCursor">Using a Cursor</a> </li></ul>
</li><li><a href="HttpCursor#wiki-1HttpCursorHttp">Accessing Cursors via HTTP</a> <ul><li><a href="HttpCursor#wiki-1HttpCursorPost">POST /_api/cursor</a> </li><li><a href="HttpCursor#wiki-1HttpCursorPostQuery">POST /_api/query</a> </li><li><a href="HttpCursor#wiki-1HttpCursorPut">PUT /_api/cursor/cursor-identifier</a> </li><li><a href="HttpCursor#wiki-1HttpCursorDelete">DELETE /_api/cursor/cursor-identifier</a> </li></ul>


  </li></ul>
</li></ul>


 <ul><li><a href="HttpQueries">HTTP Interface for AQL Queries</a> <ul><li><a href="HttpQueries#wiki-1HttpExplainPost">POST /_api/explain</a> </li><li><a href="HttpQueries#wiki-1HttpQueryPost">POST /_api/query</a>  </li></ul>
</li></ul>


 <ul><li><a href="HttpSimple">HTTP Interface for Simple Queries</a> <ul><li><a href="HttpSimple#wiki-1HttpSimpleIntro">Simple Queries</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleHttp">Working with Simples Queries using HTTP</a> <ul><li><a href="HttpSimple#wiki-1HttpSimpleAll">POST /_api/simple/all</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleByExample">POST /_api/simple/by-example</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleFirstExample">POST /_api/simple/first-example</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleRange">POST /_api/simple/range</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleNear">POST /_api/simple/near</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleWithin">POST /_api/simple/within</a> </li></ul>


  </li></ul>
</li></ul>


 <ul><li><a href="IndexCapHttp">Accessing Cap Constraints via Http</a> <ul><li><a href="IndexCapHttp#wiki-1IndexCapHttpEnsureCapConstraint">POST /_api/index</a> </li></ul>
</li></ul>


 <ul><li><a href="IndexGeoHttp">Accessing Geo Indexes via Http</a> <ul><li><a href="IndexGeoHttp#wiki-1IndexGeoHttpEnsureGeo">POST /_api/index</a> </li><li><a href="IndexGeoHttp#wiki-1IndexGeoHttpNear">POST /_api/simple/near</a> </li><li><a href="IndexGeoHttp#wiki-1IndexGeoHttpWithin">POST /_api/simple/within</a> </li></ul>
</li></ul>


 <ul><li><a href="IndexHashHttp">Accessing Hash Indexes via Http</a> <ul><li><a href="IndexHashHttp#wiki-1IndexHashHttpEnsureHash">POST /_api/index</a> </li><li><a href="IndexHashHttp#wiki-1IndexHashHttpByExample">POST /_api/simple/by-example</a> </li><li><a href="IndexHashHttp#wiki-1IndexHashHttpFirstExample">POST /_api/simple/first-example</a> </li></ul>
</li></ul>


 <ul><li><a href="IndexSkiplistHttp">Accessing Skip-List Indexes via Http</a> <ul><li><a href="IndexSkiplistHttp#wiki-1IndexSkiplistHttpEnsureSkiplist">POST /_api/index</a> </li><li><a href="IndexSkiplistHttp#wiki-1IndexSkiplistHttpRange">POST /_api/simple/range</a> </li></ul>
</li></ul>


  </li><li>Light-Weight HTTP for Administration <ul><li><a href="HttpCollection">HTTP Interface for Collections</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionIntro">Collections</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionResource">Address of a Collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionHttp">Working with Collections using HTTP</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionConstructor">Creating and Deleting Collections</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionCreate">POST /_api/collection</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionDelete">DELETE /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionTruncate">PUT /_api/collection/collection-identifier/truncate</a> </li></ul>
</li><li><a href="HttpCollection#wiki-1HttpCollectionReading">Getting Information about a Collection</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/properties</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/count</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier/figures</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-identifier</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionReadAll">GET /_api/collection/</a> </li></ul>
</li><li><a href="HttpCollection#wiki-1HttpCollectionChanging">Modifying a Collection</a> <ul><li><a href="HttpCollection#wiki-1HttpCollectionLoad">PUT /_api/collection/collection-identifier/load</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionUnload">PUT /_api/collection/collection-identifier/unload</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionProperties">PUT /_api/collection/collection-identifier/properties</a> </li><li><a href="HttpCollection#wiki-1HttpCollectionRename">PUT /_api/collection/collection-identifier/rename</a> </li></ul>
</li></ul>


  </li></ul>
</li></ul>


 <ul><li><a href="HttpIndex">HTTP Interface for Indexes</a> <ul><li><a href="HttpIndex#wiki-1HttpIndexIntro">Indexes</a> </li><li><a href="HttpIndex#wiki-1HttpIndexResource">Address of an Index</a> </li><li><a href="HttpIndex#wiki-1HttpIndexHttp">Working with Indexes using HTTP</a> <ul><li><a href="HttpIndex#wiki-1HttpIndexRead">GET /_api/index/index-handle</a> </li><li><a href="HttpIndex#wiki-1HttpIndexCreate">POST /_api/index?collection=collection-identifier</a> </li><li><a href="HttpIndex#wiki-1HttpIndexDelete">DELETE /_api/index/index-handle</a> </li><li><a href="HttpIndex#wiki-1HttpIndexReadAll">GET /_api/index?collection=index-handle</a> </li></ul>


  </li></ul>
</li></ul>


 <ul><li><a href="HttpSystem">HTTP Interface for Administration and Monitoring</a> <ul><li><a href="HttpSystem#wiki-1HttpSystemLog">GET /_admin/log</a> </li><li><a href="HttpSystem#wiki-1HttpSystemStatus">GET /_admin/status</a> </li><li><a href="HttpSystem#wiki-1HttpSystemConnectionStatistics">GET /_admin/connection-statistics</a> </li><li><a href="HttpSystem#wiki-1HttpSystemRequestStatistics">GET /_admin/request-statistics</a> </li></ul>
</li></ul>


 <ul><li><a href="HttpMisc">HTTP Interface for Miscellaneous functions</a> <ul><li><a href="HttpMisc#wiki-1HttpMiscVersion">GET /_admin/version</a> </li><li><a href="HttpMisc#wiki-1HttpMiscTime">GET /_admin/time</a> </li><li><a href="HttpMisc#wiki-1HttpMiscEcho">GET /_admin/echo</a> </li></ul>
</li></ul>


  </li><li>Interface for bulk imports <ul><li><a href="HttpImport">HTTP Interface for bulk imports</a> <ul><li><a href="HttpImport#wiki-1HttpImportSelfContained">Importing self-contained documents</a>  </li><li><a href="HttpImport#wiki-1HttpImportHeaderData">Importing headers and values</a>  </li></ul>
</li></ul>


  </li><li>Interface for batch operations <ul><li><a href="HttpBatch">HTTP Interface for Batch Requests</a> </li></ul>


  </li><li>Advanced Topics <ul><li><a href="Communication">HTTP Handling in ArangoDB</a> </li><li><a href="NamingConventions">Naming Conventions in ArangoDB</a> </li><li><a href="ArangoErrors">Error codes and meanings</a> </li></ul>
</li><li>Under Construction <ul><li><a href="Key-Value">REST Interface for storing key-value pairs</a> <ul><li><a href="Key-Value#wiki-1Key-ValuePost">POST /_api/key/collection-name/key</a> </li><li><a href="Key-Value#wiki-1Key-ValuePut">PUT /_api/key/collection-name/key</a> </li><li><a href="Key-Value#wiki-1Key-ValueGet">GET /_api/key/collection-name/key</a> </li><li><a href="Key-Value#wiki-1Key-ValueDelete">DELETE /_api/key/collection-name/key</a> </li><li><a href="Key-Value#wiki-1Key-ValueSearch">GET /_api/keys/collection-name/prefix</a> </li></ul>
</li></ul>
<ul><li><a href="HttpBlueprints">HTTP Interface for Blueprints implementations</a> <ul><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-POST#wiki-blueprints#wiki-graph">POST /_api/blueprints/graph</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-GET#wiki-blueprints#wiki-graph">GET /_api/blueprints/graph</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-DELETE#wiki-blueprints#wiki-graph">DELETE /_api/blueprints/graph</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-POST#wiki-blueprints#wiki-vertex">POST /_api/blueprints/vertex</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-GET#wiki-blueprints#wiki-vertex">GET /_api/blueprints/vertex</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-PUT#wiki-blueprints#wiki-vertex">PUT /_api/blueprints/vertex</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-DELETE#wiki-blueprints#wiki-vertex">DELETE /_api/blueprints/vertex</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-POST#wiki-blueprints#wiki-vertices">POST /_api/blueprints/vertices</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-POST#wiki-blueprints#wiki-edge">POST /_api/blueprints/edge</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-GET#wiki-blueprints#wiki-edge">GET /_api/blueprints/edge</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-PUT#wiki-blueprints#wiki-edge">PUT /_api/blueprints/edge</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-DELETE#wiki-blueprints#wiki-edge">DELETE /_api/blueprints/edge</a> </li><li><a href="HttpBlueprints#wiki-1A#wiki-JSF#wiki-POST#wiki-blueprints#wiki-edges">POST /_api/blueprints/edges</a> </li></ul>
</li></ul>
</li></ul>



