# ArangoDB for API Implementors (1.3.2)

 <a href="InstallManual">prev</a> | <a href="Home">home</a> | <a href="RefManual">next</a>


<ul><li><a href="RestDocument">REST Interface for Documents</a>
<ul><li><a href="RestDocument#wiki-1RestDocumentIntro">Documents, Identifiers, Handles </a></li>
<li><a href="RestDocument#wiki-1RestDocumentResource">Address and ETag of a Document </a></li>
<li><a href="RestDocument#wiki-1RestDocumentHttp">Working with Documents using REST </a>
<ul><li><a href="RestDocument#wiki-1RestDocumentRead">GET /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentCreate">POST /_api/document?collection=collection-name</a></li>
<li><a href="RestDocument#wiki-1RestDocumentReplace">PUT /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentUpdate">PATCH /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentDelete">DELETE /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentHead">HEAD /_api/document/document-handle</a></li>
<li><a href="RestDocument#wiki-1RestDocumentReadAll">GET /_api/document?collection=collection-name</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="RestEdge">REST Interface for Edges</a>
<ul><li><a href="RestEdge#wiki-1RestEdgeIntro">Documents, Identifiers, Handles </a></li>
<li><a href="RestEdge#wiki-1RestEdgeResource">Address and ETag of an Edge </a></li>
<li><a href="RestEdge#wiki-1RestEdgeHttp">Working with Edges using REST </a>
<ul><li><a href="RestEdge#wiki-1RestEdgeRead">GET /_api/edge/document-handle</a></li>
<li><a href="RestEdge#wiki-1RestEdgeCreate">POST /_api/edge?collection=collection-name&from=from-handle&to=to-handle</a></li>
<li><a href="RestEdge#wiki-1RestEdgeUpdate">PUT /_api/edge/document-handle</a></li>
<li><a href="RestEdge#wiki-1RestEdgeUpdate">PATCH /_api/edge/document-handle</a></li>
<li><a href="RestEdge#wiki-1RestEdgeDelete">DELETE /_api/edge/document-handle</a></li>
<li><a href="RestEdge#wiki-1RestEdgeHead">HEAD /_api/edge/document-handle</a></li>
<li><a href="RestEdge#wiki-1RestEdgeEdges">GET /_api/edges/collection-name?vertex=vertex-handle&directory=direction</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="HttpCursor">HTTP Interface for AQL Query Cursors</a>
<ul><li><a href="HttpCursor#wiki-1HttpCursorIntro">Database Cursors </a></li>
<li><a href="HttpCursor#wiki-1HttpCursorResults">Retrieving query results </a>
<ul><li><a href="HttpCursor#wiki-1HttpCursorResultsSingle">Single roundtrip </a></li>
<li><a href="HttpCursor#wiki-1HttpCursorResultsCursor">Using a Cursor </a></li>
</ul>
</li>
<li><a href="HttpCursor#wiki-1HttpCursorHttp">Accessing Cursors via HTTP </a>
<ul><li><a href="HttpCursor#wiki-1HttpCursorPost">POST /_api/cursor</a></li>
<li><a href="HttpCursor#wiki-1HttpCursorPostQuery">POST /_api/query</a></li>
<li><a href="HttpCursor#wiki-1HttpCursorPut">PUT /_api/cursor/cursor-identifier</a></li>
<li><a href="HttpCursor#wiki-1HttpCursorDelete">DELETE /_api/cursor/cursor-identifier</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="HttpQuery">HTTP Interface for AQL Queries</a>
<ul><li><a href="HttpQuery#wiki-1HttpExplainPost">POST /_api/explain</a></li>
<li><a href="HttpQuery#wiki-1HttpQueryPost">POST /_api/query</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="HttpAqlFunctions">HTTP Interface for AQL User Functions Management</a>
<ul><li><a href="HttpAqlFunctions#wiki-1HttpAqlFunctionsIntro">AQL User Functions Management </a>
<ul><li><a href="HttpAqlFunctions#wiki-1HttpAqlFunctionsSave">POST /_api/aqlfunction</a></li>
<li><a href="HttpAqlFunctions#wiki-1HttpAqlFunctionsRemove">DELETE /_api/aqlfunction/functionname</a></li>
<li><a href="HttpAqlFunctions#wiki-1HttpAqlFunctionsList">GET /_api/aqlfunction</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="HttpSimple">HTTP Interface for Simple Queries</a>
<ul><li><a href="HttpSimple#wiki-1HttpSimpleIntro">Simple Queries </a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleHttp">Working with Simples Queries using HTTP </a>
<ul><li><a href="HttpSimple#wiki-1HttpSimpleAll">PUT /_api/simple/all</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleByExample">PUT /_api/simple/by-example</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleFirstExample">PUT /_api/simple/first-example</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleAny">PUT /_api/simple/any</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleRange">PUT /_api/simple/range</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleNear">PUT /_api/simple/near</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleWithin">PUT /_api/simple/within</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleFulltext">PUT /_api/simple/fulltext</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleRemoveByExample">PUT /_api/simple/remove-by-example</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleReplaceByExample">PUT /_api/simple/replace-by-example</a></li>
<li><a href="HttpSimple#wiki-1HttpSimpleUpdateByExample">PUT /_api/simple/update-by-example</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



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
<li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-name/properties</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-name/count</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-name/figures</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-name/revision</a></li>
<li><a href="HttpCollection#wiki-1HttpCollectionRead">GET /_api/collection/collection-name</a></li>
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



<ul><li><a href="IndexCapHttp">Accessing Cap Constraints via Http</a>
<ul><li><a href="IndexCapHttp#wiki-1IndexCapHttpEnsureCapConstraint">POST /_api/index</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="IndexHashHttp">Accessing Hash Indexes via Http</a>
<ul><li><a href="IndexHashHttp#wiki-1IndexHashHttpEnsureHash">POST /_api/index</a></li>
<li><a href="IndexHashHttp#wiki-1IndexHashHttpByExample">PUT /_api/simple/by-example</a></li>
<li><a href="IndexHashHttp#wiki-1IndexHashHttpFirstExample">PUT /_api/simple/first-example</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="IndexSkiplistHttp">Accessing Skip-List Indexes via Http</a>
<ul><li><a href="IndexSkiplistHttp#wiki-1IndexSkiplistHttpEnsureSkiplist">POST /_api/index</a></li>
<li><a href="IndexSkiplistHttp#wiki-1IndexSkiplistHttpRange">PUT /_api/simple/range</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="IndexGeoHttp">Accessing Geo Indexes via Http</a>
<ul><li><a href="IndexGeoHttp#wiki-1IndexGeoHttpEnsureGeo">POST /_api/index</a></li>
<li><a href="IndexGeoHttp#wiki-1IndexGeoHttpNear">PUT /_api/simple/near</a></li>
<li><a href="IndexGeoHttp#wiki-1IndexGeoHttpWithin">PUT /_api/simple/within</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="IndexFulltextHttp">Accessing Fulltext Indexes via Http</a>
<ul><li><a href="IndexFulltextHttp#wiki-1IndexFulltextHttpEnsureFulltextIndex">POST /_api/index</a></li>
<li><a href="IndexFulltextHttp#wiki-1IndexFulltextHttpFulltext">PUT /_api/simple/fulltext</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="HttpTransactions">HTTP Interface for Transactions</a>
<ul><li><a href="HttpTransactions#wiki-1HttpTransactionsIntro">Transactions </a></li>
<li><a href="HttpTransactions#wiki-1HttpTransactionsHttp">Executing Transactions via HTTP </a>
<ul><li><a href="HttpTransactions#wiki-1HttpTransactionsPost">POST /_api/transactions</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="HttpGraph">HTTP Interface for Graphs</a>
<ul><li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-graph">POST /_api/graph</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-GET#wiki-graph#wiki-graph">GET /_api/graph</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-DELETE#wiki-graph#wiki-graph">DELETE /_api/graph</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-vertex">POST /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-GET#wiki-graph#wiki-vertex">GET /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-PUT#wiki-graph#wiki-vertex">PUT /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-PATCH#wiki-graph#wiki-vertex">PATCH /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-DELETE#wiki-graph#wiki-vertex">DELETE /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-vertices">POST /_api/graph/graph-name/vertices</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-edge">POST /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-GET#wiki-graph#wiki-edge">GET /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-PUT#wiki-graph#wiki-edge">PUT /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-PATCH#wiki-graph#wiki-edge">PATCH /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-DELETE#wiki-graph#wiki-edge">DELETE /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-edges">POST /_api/graph/graph-name/edges</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="HttpImport">HTTP Interface for bulk imports</a>
<ul><li><a href="HttpImport#wiki-1HttpImportSelfContained">Importing self-contained documents </a></li>
<li><a href="HttpImport#wiki-1HttpImportHeaderData">Importing headers and values </a></li>
<li><a href="HttpImport#wiki-1HttpImportEdges">Importing in edge collections </a> </li>
</ul>
</li>
</ul>



<ul><li><a href="HttpBatch">HTTP Interface for Batch Requests</a> </li>
</ul>



<ul><li><a href="HttpSystem">HTTP Interface for Administration and Monitoring</a>
<ul><li><a href="HttpSystem#wiki-1HttpSystemLog">GET /_admin/log</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemRoutingReloads">POST /_admin/routing/reload</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemFlushServerModules">POST /_admin/modules/flush</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemAdminStatistics">GET /_admin/statistics</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemAdminStatisticsDescription">GET /_admin/statistics-descriptions</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="HttpUser">HTTP Interface for User Management</a>
<ul><li><a href="HttpUser#wiki-1HttpUserIntro">User Management </a>
<ul><li><a href="HttpUser#wiki-1HttpUserSave">POST /_api/user</a></li>
<li><a href="HttpUser#wiki-1HttpUserReplace">PUT /_api/user/username</a></li>
<li><a href="HttpUser#wiki-1HttpUserUpdate">PATCH /_api/user/username</a></li>
<li><a href="HttpUser#wiki-1HttpUserRemove">DELETE /_api/user/username</a></li>
<li><a href="HttpUser#wiki-1HttpUserDocument">GET /_api/user/username</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="HttpMisc">HTTP Interface for Miscellaneous functions</a>
<ul><li><a href="HttpMisc#wiki-1HttpMiscVersion">GET /_admin/version</a></li>
<li><a href="HttpMisc#wiki-1HttpMiscTime">GET /_admin/time</a></li>
<li><a href="HttpMisc#wiki-1HttpMiscEcho">GET /_admin/echo</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="Communication">HTTP Handling in ArangoDB</a>
<ul><li><a href="Communication#wiki-1CommunicationKeepAlive">Keep-Alive and Authentication </a></li>
<li><a href="Communication#wiki-1CommunicationErrors">Error Handling </a></li>
<li><a href="Communication#wiki-1CommunicationCors">Cross Origin Resource Sharing (CORS) requests </a> </li>
</ul>
</li>
</ul>



<ul><li><a href="NamingConventions">Naming Conventions in ArangoDB</a>
<ul><li><a href="NamingConventions#wiki-1CollectionNames">Collection Names </a></li>
<li><a href="NamingConventions#wiki-1DocumentKeys">Document Keys </a></li>
<li><a href="NamingConventions#wiki-1AttributeNames">Attribute Names </a> </li>
</ul>
</li>
</ul>



<ul><li><a href="ImplementorManualArangoErrors">Error codes and meanings</a> </li>
</ul>


 


