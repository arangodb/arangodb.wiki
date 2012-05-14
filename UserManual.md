# ArangoDB's User Manual

<ul><li><a href="UserManualBasics">About ArangoDB</a> <ul><li><a href="UserManualBasics#wiki-1UserManualServerStartStop">Starting the ArangoDB Server</a> <ul><li><a href="UserManualBasics#wiki-1UserManualServerStartStopOptions">Frequently Used Options</a> </li></ul>
</li><li><a href="UserManualBasics#wiki-1UserManualServerFE">ArangoDB's Front-End</a> </li><li><a href="UserManualBasics#wiki-1UserManualShellStartStop">Starting the ArangoDB Shell</a> <ul><li><a href="UserManualBasics#wiki-1UserManualShellStartStopOptions">Command-Line Options</a> </li></ul>
</li><li><a href="UserManualBasics#wiki-1UserManualServerStartStopDebug">Starting the ArangoDB Emergency Console</a>  </li></ul>
</li></ul>



 <ul><li><a href="ShellDocument">Handling Documents</a> <ul><li><a href="ShellDocument#wiki-1ShellDocumentIntro">Documents, Identifiers, Handles</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentResource">Address and ETag of an Document</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentShell">Working with Documents</a> <ul><li><a href="ShellDocument#wiki-1ShellDocumentCollectionMethods">Collection Methods</a> <ul><li><a href="ShellDocument#wiki-1ShellDocumentRead">collection.document(document-handle)</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentCreate">collection.save(data)</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentUpdate">collection.replace(document, data)</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentDelete">collection.remove(document)</a> </li></ul>
</li><li><a href="ShellDocument#wiki-1ShellDocumentDatabaseMethods">Database Methods</a> <ul><li><a href="ShellDocument#wiki-1ShellDocumentDbRead">db._document(document-handle)</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentDbUpdate">db._replace(document-handle, data)</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentDbDelete">db._remove(document-handle)</a> </li></ul>
</li></ul>



  </li></ul>
</li></ul>



 <ul><li><a href="ShellEdge">Handling Edges</a> <ul><li><a href="ShellEdge#wiki-1ShellEdgeIntro">Edges, Identifiers, Handles</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeShell">Working with Edges</a> <ul><li><a href="ShellEdge#wiki-1ShellEdgeCreate">edge-collection.save(from, to, data)</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeEdges">edge-collection.edges(vertex)</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeInEdges">edge-collection.inEdges(vertex)</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeOutEdges">edge-collection.outEdges(vertex)</a> </li></ul>



  </li></ul>
</li></ul>



 <ul><li><a href="SimpleQueries">Simple Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueriesQueries">Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryAll">collection.all</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryByExample">collection.byExample</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryFirstExample">collection.firstExample</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCollectionCount">collection.count</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryToArray">collection.toArray</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesGeoQueries">Geo Queries</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryNear">collection.near</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryWithin">collection.within</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryGeo">collection.geo</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesPagination">Pagination</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryLimit">query.limit</a> </li><li><a href="SimpleQueries#wiki-1SimpleQuerySkip">query.skip</a> </li></ul>
</li><li><a href="SimpleQueries#wiki-1SimpleQueriesCursor">Sequential Access and Cursors</a> <ul><li><a href="SimpleQueries#wiki-1SimpleQueryHasNext">query.hasNext</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryNext">query.next</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryDispose">query.dispose</a> </li><li><a href="SimpleQueries#wiki-1SimpleQueryCount">query.count</a> </li></ul>
</li></ul>
</li></ul>



 <ul><li><a href="Aql">ArangoDB Query Language (AQL)</a> <ul><li><a href="Aql#wiki-1AqlPurpose">Introduction</a>  </li><li><a href="Aql#wiki-1AqlBasics">Language basics</a> <ul><li><a href="Aql#wiki-1AqlWhitespace">Whitespace</a> </li><li><a href="Aql#wiki-1AqlKeywords">Keywords</a> </li><li><a href="Aql#wiki-1AqlNames">Names</a> </li><li><a href="Aql#wiki-1AqlTypes">Data types</a> </li><li><a href="Aql#wiki-1AqlParameter">Bind parameters</a> </li><li><a href="Aql#wiki-1AqlTypeOrder">Type and value order</a> </li><li><a href="Aql#wiki-1AqlData">Accessing data from collections</a> </li><li><a href="Aql#wiki-1AqlOperators">Operators</a> </li><li><a href="Aql#wiki-1AqlFunctions">Functions</a> </li></ul>
</li><li><a href="Aql#wiki-1AqlOperations">High-level operations</a> <ul><li><a href="Aql#wiki-1AqlOperationFor">FOR</a> </li><li><a href="Aql#wiki-1AqlOperationReturn">RETURN</a> </li><li><a href="Aql#wiki-1AqlOperationFilter">FILTER</a> </li><li><a href="Aql#wiki-1AqlOperationSort">SORT</a> </li><li><a href="Aql#wiki-1AqlOperationLimit">LIMIT</a> </li><li><a href="Aql#wiki-1AqlOperationLet">LET</a> </li><li><a href="Aql#wiki-1AqlOperationCollect">COLLECT</a> </li></ul>
</li><li><a href="Aql#wiki-1AqlAdvanced">Advanced features</a> <ul><li><a href="Aql#wiki-1AqlSubqueries">Subqueries</a> </li><li><a href="Aql#wiki-1AqlExpansion">Variable expansion</a> </li></ul>
</li></ul>
</li></ul>



 <ul><li><a href="CommandLine">Command-Line Options</a> <ul><li><a href="CommandLine#wiki-1CommandLineGeneralOptions">General Options</a> <ul><li><a href="CommandLine#wiki-1CommandLineHelp">help</a> </li><li><a href="CommandLine#wiki-1CommandLineVersion">version</a> </li><li><a href="CommandLine#wiki-1CommandLineConfiguration">configuration</a> </li><li><a href="CommandLine#wiki-1CommandLineDaemon">daemon</a> </li><li><a href="CommandLine#wiki-1CommandLineSupervisor">supervisor</a> </li><li><a href="CommandLine#wiki-1CommandLineUid">uid</a> </li><li><a href="CommandLine#wiki-1CommandLineGid">gid</a> </li><li><a href="CommandLine#wiki-1CommandLinePidFile">pid-file</a> </li></ul>
</li><li><a href="CommandLine#wiki-1CommandLineArango">Command-Line Options for the ArangoDB</a> <ul><li><a href="CommandLine#wiki-1CommandLineArangoHttpPort">server.http-port</a> </li><li><a href="CommandLine#wiki-1CommandLineArangoAdminPort">server.admin-port</a> </li><li><a href="CommandLine#wiki-1CommandLineArangoDirectory">database.directory</a> </li><li><a href="CommandLine#wiki-1CommandLineArangoMaximalJournalSize">database.maximal-journal-size</a> </li><li><a href="CommandLine#wiki-1CommandLineArangoRemoveOnDrop">database.remove-on-drop</a> </li></ul>
</li><li><a href="CommandLine#wiki-1CommandLineLoggingInc">Command-Line Options for Logging</a> <ul><li><a href="CommandLineLogging#wiki-1CommandLineLoggingGeneral">General Logging Options</a> <ul><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFile">log.file</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogSeverity">log.severity</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogSyslog">log.syslog</a> </li></ul>
</li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingHuman">Human Readable Logging</a> <ul><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogLevel">log.level</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogLineNumber">log.line-number</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogPrefix">log.prefix</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogThread">log.thread</a> </li></ul>
</li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingMachine">Maschine Readable Logging</a> <ul><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogApplication">log.application</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFacility">log.facility</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFormat">log.format</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogHostName">log.hostname</a> </li></ul>
</li></ul>



  </li><li><a href="CommandLine#wiki-1CommandLineSchedulerInc">Command-Line Options for Communication</a> <ul><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerThreads">scheduler.threads</a> </li><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerBackend">scheduler.backend</a> </li><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerShowIoBackends">show-io-backends</a> </li></ul>



  </li><li><a href="CommandLine#wiki-1CommandLineRandomInc">Command-Line Options for Random Numbers</a> <ul><li><a href="CommandLineRandom#wiki-1CommandLineRandomGenerator">random.generator</a> </li><li><a href="CommandLineRandom#wiki-1CommandLineRandomGenerator">random.no-seed</a> </li></ul>



  </li></ul>
</li></ul>



 


