# ArangoDB's User Manual (1.3.devel)

 <a href="Upgrading13">prev</a> | <a href="Home">home</a> | <a href="DbaManual">next</a>


<ul><li><a href="FirstStepsArangoDB">First Steps with ArangoDB</a>
<ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBIntro">What is ArangoDB? </a></li>
<li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBServerStart">Getting Familiar with ArangoDB </a></li>
<li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBFirstSteps">Exploring Collections and Documents </a>
<ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBConnecting">Starting the JavaScript shell </a></li>
<li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBTroubleShooting">Troubleshooting </a></li>
<li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBQuerying">Querying For Documents </a></li>
<li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBFE">ArangoDB's Front-End </a></li>
</ul>
</li>
<li><a href="FirstStepsArangoDB#wiki-1FirstStepsServerStartStop">Details about the ArangoDB Server </a>
<ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsServerStartStopOptions">Frequently Used Options </a></li>
</ul>
</li>
<li><a href="FirstStepsArangoDB#wiki-1FirstStepsShellStartStop">Details about the ArangoDB Shell </a>
<ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsShellStartStopOptions">Command-Line Options </a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="UserManualArangosh">The Arango Shell</a> </li>
</ul>



<ul><li><a href="UserManualWebInterface">ArangoDB's Web-Interface</a>
<ul><li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceCollections">Collections Tab </a></li>
<li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceQuery">Query Tab </a></li>
<li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceShell">Shell Tab </a></li>
<li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceLogs">Logs Tab </a></li>
<li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceStatistics">Statistics Tab </a> </li>
</ul>
</li>
</ul>



<ul><li><a href="HandlingCollections">Handling Collections</a>
<ul><li><a href="HandlingCollections#wiki-1HandlingCollectionsIntro">JavaScript Interface to Collections </a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsResource">Address of a Collection </a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsShell">Working with Collections </a>
<ul><li><a href="HandlingCollections#wiki-1HandlingCollectionsCollectionMethods">Collection Methods </a>
<ul><li><a href="HandlingCollections#wiki-1HandlingCollectionsDrop">collection.drop</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsFigures">collection.figures</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsProperties">collection.properties</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsRevision">collection.revision</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsLoad">collection.load</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsUnload">collection.unload</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsUnload">collection.rename</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsTruncate">collection.truncate</a></li>
</ul>
</li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsDatabaseMethods">Database Methods </a>
<ul><li><a href="HandlingCollections#wiki-1HandlingCollectionsRead">db._collection</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsReadAll">db._collections</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsReadShortCut">db.collection-name</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsCreate">db._create</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsDropDb">db._drop</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsTruncateDb">db._truncate</a> </li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="HandlingDocuments">Handling Documents</a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsIntro">Documents, Identifiers, Handles </a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsResource">Address and ETag of a Document </a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsShell">Working with Documents </a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsCollectionMethods">Collection Methods </a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsRead">collection.document</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsAny">collection.any</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsCreate">collection.save</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsReplace">collection.replace</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsUpdate">collection.update</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsRemove">collection.remove</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsRemoveByExample">collection.removeByExample</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsReplaceByExample">collection.replaceByExample</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsUpdateByExample">collection.updateByExample</a></li>
</ul>
</li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsDatabaseMethods">Database Methods </a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsDbRead">db._document</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsDbReplace">db._replace</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsDbUpdate">db._update</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsDbRemove">db._remove</a> </li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="HandlingEdges">Handling Edges</a>
<ul><li><a href="HandlingEdges#wiki-1HandlingEdgesIntro">Edges, Identifiers, Handles </a></li>
<li><a href="HandlingEdges#wiki-1HandlingEdgesShell">Working with Edges </a>
<ul><li><a href="HandlingEdges#wiki-1HandlingEdgesCreate">edge-collection.save</a></li>
<li><a href="HandlingEdges#wiki-1HandlingEdgesEdges">edge-collection.edges</a></li>
<li><a href="HandlingEdges#wiki-1HandlingEdgesInEdges">edge-collection.inEdges</a></li>
<li><a href="HandlingEdges#wiki-1HandlingEdgesOutEdges">edge-collection.outEdges</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="SimpleQueries">Simple Queries</a>
<ul><li><a href="SimpleQueries#wiki-1SimpleQueriesQueries">Queries </a>
<ul><li><a href="SimpleQueries#wiki-1SimpleQueryAll">collection.all</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryByExample">collection.byExample</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryFirstExample">collection.firstExample</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryRange">collection.range</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryAny">collection.any</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryCollectionCount">collection.count</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryToArray">collection.toArray</a></li>
</ul>
</li>
<li><a href="SimpleQueries#wiki-1SimpleQueriesGeoQueries">Geo Queries </a>
<ul><li><a href="SimpleQueries#wiki-1SimpleQueryNear">collection.near</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryWithin">collection.within</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryGeo">collection.geo</a></li>
</ul>
</li>
<li><a href="SimpleQueries#wiki-1SimpleQueriesFulltext">Fulltext queries </a>
<ul><li><a href="SimpleQueries#wiki-1SimpleQueryFulltext">collection.fulltext</a></li>
</ul>
</li>
<li><a href="SimpleQueries#wiki-1SimpleQueriesPagination">Pagination </a>
<ul><li><a href="SimpleQueries#wiki-1SimpleQueryLimit">query.limit</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQuerySkip">query.skip</a></li>
</ul>
</li>
<li><a href="SimpleQueries#wiki-1SimpleQueriesCursor">Sequential Access and Cursors </a>
<ul><li><a href="SimpleQueries#wiki-1SimpleQueryHasNext">query.hasNext</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryNext">query.next</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQuerySetBatchSize">query.setBatchSize</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryGetBatchSize">query.getBatchSize</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryExecute">query.execute</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryDispose">query.dispose</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryCount">query.count</a></li>
</ul>
</li>
<li><a href="SimpleQueries#wiki-1SimpleQueriesModify">Modification Queries </a>
<ul><li><a href="SimpleQueries#wiki-1SimpleQueryRemoveByExample">collection.removeByExample</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryReplaceByExample">collection.replaceByExample</a></li>
<li><a href="SimpleQueries#wiki-1SimpleQueryUpdateByExample">collection.updateByExample</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="Aql">ArangoDB's Query Language (AQL)</a>
<ul><li><a href="Aql#wiki-1AqlPurpose">Introduction </a></li>
<li><a href="Aql#wiki-1AqlHowToUse">How to invoke AQL </a></li>
<li><a href="Aql#wiki-1AqlQueryResults">Query results </a></li>
<li><a href="Aql#wiki-1AqlBasics">Language basics </a>
<ul><li><a href="Aql#wiki-1AqlWhitespace">Whitespace </a></li>
<li><a href="Aql#wiki-1AqlComments">Comments </a></li>
<li><a href="Aql#wiki-1AqlKeywords">Keywords </a></li>
<li><a href="Aql#wiki-1AqlNames">Names </a></li>
<li><a href="Aql#wiki-1AqlTypes">Data types </a></li>
<li><a href="Aql#wiki-1AqlParameter">Bind parameters </a></li>
<li><a href="Aql#wiki-1AqlTypeOrder">Type and value order </a></li>
<li><a href="Aql#wiki-1AqlData">Accessing data from collections </a></li>
<li><a href="Aql#wiki-1AqlOperators">Operators </a></li>
<li><a href="Aql#wiki-1AqlFunctions">Functions </a></li>
</ul>
</li>
<li><a href="Aql#wiki-1AqlOperations">High-level operations </a>
<ul><li><a href="Aql#wiki-1AqlOperationFor">FOR </a></li>
<li><a href="Aql#wiki-1AqlOperationReturn">RETURN </a></li>
<li><a href="Aql#wiki-1AqlOperationFilter">FILTER </a></li>
<li><a href="Aql#wiki-1AqlOperationSort">SORT </a></li>
<li><a href="Aql#wiki-1AqlOperationLimit">LIMIT </a></li>
<li><a href="Aql#wiki-1AqlOperationLet">LET </a></li>
<li><a href="Aql#wiki-1AqlOperationCollect">COLLECT </a></li>
</ul>
</li>
<li><a href="Aql#wiki-1AqlAdvanced">Advanced features </a>
<ul><li><a href="Aql#wiki-1AqlSubqueries">Subqueries </a></li>
<li><a href="Aql#wiki-1AqlExpansion">Variable expansion </a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="ExtendingAql">Extending AQL with User Functions</a>
<ul><li><a href="ExtendingAql#wiki-1ExtendingAqlConventions">Conventions </a></li>
<li><a href="ExtendingAql#wiki-1ExtendingAqlHowTo">Registering and Unregistering User Functions </a> </li>
</ul>
</li>
</ul>



<ul><li><a href="AqlExamples">AQL Examples</a> </li>
</ul>



<ul><li><a href="UserManualActions">ArangoDB's Actions</a>
<ul><li><a href="UserManualActions#wiki-1UserManualActionsIntro">Introduction to User Actions</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsHelloWorld">A Hello World Example</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsMatches">Matching a URL</a>
<ul><li><a href="UserManualActions#wiki-1UserManualActionsMatchesExact">Exact Match</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsMatchesPrefix">Prefix Match</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsMatchesParameterized">Parameterized Match</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsMatchesConstraint">Constraint Match</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsMatchesOptional">Optional Match</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsMatchesMethod">Method Restriction</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsMatching">More on Matching</a></li>
</ul>
</li>
<li><a href="UserManualActions#wiki-1UserManualActionsHelloJson">A Hello World Example for JSON</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsContent">Delivering Content</a>
<ul><li><a href="UserManualActions#wiki-1UserManualActionsContentStatic">Static Content</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsContentAction">A Simple Action</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsContentController">Action Controller</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsContentPrefix">Prefix Action Controller</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsFunctionAction">Function Action</a></li>
</ul>
</li>
<li><a href="UserManualActions#wiki-1UserManualActionsReqRes">Requests and Responses</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsModify">Modifying Request and Response</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsHandlers">Writing dynamic action handlers</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsCache">A Word about Caching</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsAdvanced">Advanced Usages</a>
<ul><li><a href="UserManualActions#wiki-1UserManualActionsAdvancedRedirects">Redirects</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsAdvancedBundles">Routing Bundles</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsAdvancedMiddleware">Writing Middleware</a></li>
</ul>
</li>
<li><a href="UserManualActions#wiki-1UserManualActionsApplicationDeployment">Application Deployment</a>
<ul><li><a href="UserManualActions#wiki-1UserManualActionsDeployingStaticPages">Deploying Static Pages</a></li>
<li><a href="UserManualActions#wiki-1UserManualActionsDeployingModules">Deploying Modules</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="Transactions">Transactions</a>
<ul><li><a href="Transactions#wiki-1TransactionsIntroduction">Introduction </a></li>
<li><a href="Transactions#wiki-1TransactionsInvocation">Transaction invocation </a></li>
<li><a href="Transactions#wiki-1TransactionsParameters">Passing parameters to transactions </a></li>
<li><a href="Transactions#wiki-1TransactionsDisallowedOperations">Disallowed operations </a></li>
<li><a href="Transactions#wiki-1TransactionsLocking">Locking and isolation </a></li>
<li><a href="Transactions#wiki-1TransactionsDurability">Durability </a></li>
<li><a href="Transactions#wiki-1TransactionsLimitations">Limitations </a> </li>
</ul>
</li>
</ul>



<ul><li><a href="CommandLine">Command-Line Options</a>
<ul><li><a href="CommandLine#wiki-1CommandLineGeneralOptions">General Options </a>
<ul><li><a href="CommandLine#wiki-1CommandLineHelp">help</a></li>
<li><a href="CommandLine#wiki-1CommandLineVersion">version</a></li>
<li><a href="CommandLine#wiki-1CommandLineUpgrade">upgrade</a></li>
<li><a href="CommandLine#wiki-1CommandLineConfiguration">configuration</a></li>
<li><a href="CommandLine#wiki-1CommandLineDaemon">daemon</a></li>
<li><a href="CommandLine#wiki-1CommandLineDefaultLanguage">default-language</a></li>
<li><a href="CommandLine#wiki-1CommandLineSupervisor">supervisor</a></li>
<li><a href="CommandLine#wiki-1CommandLineUid">uid</a></li>
<li><a href="CommandLine#wiki-1CommandLineGid">gid</a></li>
<li><a href="CommandLine#wiki-1CommandLinePidFile">pid-file</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineArangod">Command-Line Options for arangod </a>
<ul><li><a href="CommandLine#wiki-1CommandLineArangoEndpoint">server.endpoint</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoDisableAuthentication">server.disable-authentication</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoKeepAliveTimeout">server.keep-alive-timeout</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoKeyFile">server.keyfile</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoCaFile">server.cafile</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoSslProtocol">server.ssl-protocol</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoSslCacheMode">server.ssl-cache</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoSslOptions">server.ssl-options</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoSslCipherList">server.ssl-cipher-list</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoDisableAdminInterface">server.disable-admin-interface</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoDisableStatistics">server.disable-statistics</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoDirectory">database.directory</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoMaximalJournalSize">database.maximal-journal-size</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoWaitForSync">database.wait-for-sync</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoForceSyncProperties">database.force-sync-properties</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoForceSyncShapes">database.force-sync-shapes</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoRemoveOnDrop">database.remove-on-compacted</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoJsGcFrequency">javascript.gc-frequency</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoJsGcInterval">javascript.gc-interval</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoJsV8Options">javascript.v8-options</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineLogging">Command-Line Options for Logging </a>
<ul><li><a href="CommandLine#wiki-1CommandLineLoggingGeneral">General Logging Options </a>
<ul><li><a href="CommandLine#wiki-1CommandLineLoggingLogFile">log.file</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogSeverity">log.severity</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogSyslog">log.syslog</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineLoggingHuman">Human Readable Logging </a>
<ul><li><a href="CommandLine#wiki-1CommandLineLoggingLogLevel">log.level</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogLineNumber">log.line-number</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogPrefix">log.prefix</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogThread">log.thread</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogFilter">log.filter</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineLoggingMachine">Machine Readable Logging </a>
<ul><li><a href="CommandLine#wiki-1CommandLineLoggingLogApplication">log.application</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogFacility">log.facility</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogFormat">log.format</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogHostName">log.hostname</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineScheduler">Command-Line Options for Communication </a>
<ul><li><a href="CommandLine#wiki-1CommandLineSchedulerThreads">scheduler.threads</a></li>
<li><a href="CommandLine#wiki-1CommandLineSchedulerBackend">scheduler.backend</a></li>
<li><a href="CommandLine#wiki-1CommandLineSchedulerShowIoBackends">show-io-backends</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineRandom">Command-Line Options for Random Numbers </a>
<ul><li><a href="CommandLine#wiki-1CommandLineRandomGenerator">random.generator</a></li>
<li><a href="CommandLine#wiki-1CommandLineRandomGenerator">random.no-seed</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="Glossary#wiki-1GlossaryIntro">Glossary </a> </li>
</ul>



