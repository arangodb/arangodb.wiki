# ArangoDB's Reference Manual (1.3.devel)

 <a href="ImplementorManual">prev</a> | <a href="Home">home</a> | <a href="NewFeatures12">next</a>


<ul><li><a href="JSModules">JavaScript Modules</a>
<ul><li><a href="JSModules#wiki-1JSModulesIntro">Introduction to Javascript Modules</a>
<ul><li><a href="JSModules#wiki-1JSModulesCommonJS">CommonJS Modules</a></li>
<li><a href="JSModules#wiki-1JSModulesArangoDB">ArangoDB Specific Modules</a></li>
<li><a href="JSModules#wiki-1JSModulesNode">Node Modules</a></li>
<li><a href="JSModules#wiki-1JSModulesNPM">Node Packages</a></li>
<li><a href="JSModules#wiki-1JSModulesRequire">require</a></li>
</ul>
</li>
<li><a href="JSModules#wiki-1JSModulesPath">Modules Path versus Modules Collection</a>
<ul><li><a href="JSModules#wiki-1JSModulesNormalization">Path Normalization</a></li>
<li><a href="JSModules#wiki-1JSModulesCache">Modules Cache</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="JSModuleConsole">Module "console"</a>
<ul><li><a href="JSModuleConsole#wiki-1JSModuleConsoleIntro">Console Module</a>
<ul><li><a href="JSModuleConsole#wiki-1JSModuleConsoleAssert">console.assert</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleDebug">console.debug</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleDir">console.dir</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleError">console.error</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleGetline">console.getline</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleGroup">console.group</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleGroupEnd">console.groupEnd</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleInfo">console.info</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleLog">console.log</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleTime">console.time</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleTimeEnd">console.timeEnd</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleTrace">console.timeEnd</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleWarn">console.warn</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="JSModuleFs">Module "fs"</a>
<ul><li><a href="JSModuleFs#wiki-1JSModuleFsIntro">File System Module</a>
<ul><li><a href="JSModuleFs#wiki-1JSModuleFsExists">fs.exists</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsIsDirectory">fs.isDirectory</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsIsFile">fs.isFile</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsList">fs.list</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsListTree">fs.listTree</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsMove">fs.move</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsRemove">fs.read</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsRead64">fs.read64</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsRemove">fs.remove</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="JSModuleGraph">Module "graph"</a>
<ul><li><a href="JSModuleGraph#wiki-1JSModuleGraphIntro">First Steps with Graphs</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraph">Graph Constructors and Methods</a>
<ul><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphAddEdge">Graph.addEdge</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphAddVertex">Graph.addVertex</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphConstructor">Graph constructor</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertex">Graph.getEdges</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertex">Graph.getVertex</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertices">Graph.getVertices</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphRemoveEdge">Graph.removeEdge</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphRemoveVertex">Graph.removeVertex</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphDrop">Graph.drop</a></li>
</ul>
</li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertex">Vertex Methods</a>
<ul><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexAddInEdge">Vertex.addInEdge</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexAddOutEdge">Vertex.addOutEdge</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexEdges">Vertex.edges</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetId">Vertex.getId</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetInEdges">Vertex.getInEdges</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetOutEdges">Vertex.getOutEdges</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetEdges">Vertex.getEdges</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetProperty">Vertex.getProperty</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetPropertyKeys">Vertex.getPropertyKeys</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexProperties">Vertex.properties</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexSetProperty">Vertex.setProperty</a></li>
</ul>
</li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdge">Edge Methods</a>
<ul><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetId">Edge.getId</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetInVertex">Edge.getInVertex</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetLabel">Edge.getLabel</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetOutVertex">Edge.getOutVertex</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetPeerVertex">Edge.getPeerVertex</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetProperty">Edge.getProperty</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetPropertyKeys">Edge.getPropertyKeys</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeProperties">Edge.properties</a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeSetProperty">Edge.setProperty</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsBasics">Basics </a>
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsGetErrorMessage">actions.getErrorMessage</a></li>
</ul>
</li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsHTTP">Standard HTTP Result Generators </a>
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsResultOk">actions.resultOK</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultBad">actions.resultBad</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultNotFound">actions.resultNotFound</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultUnsupported">actions.resultUnsupported</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultError">actions.resultError</a></li>
</ul>
</li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsArangoDB">ArangoDB Result Generators </a>
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsCollectionNotFound">actions.collectionNotFound</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsIndexNotFound">actions.indexNotFound</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultException">actions.resultException</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="jsUnity">Using jsUnity and node-jscoverage</a>
<ul><li><a href="jsUnity#wiki-1jsUnityIntro">jsUnity</a></li>
<li><a href="jsUnity#wiki-1jsUnityRunningTest">Running jsUnity Tests</a></li>
<li><a href="jsUnity#wiki-1jsUnityRunningCoverage">Running jsUnity Tests with Coverage</a> </li>
</ul>
</li>
</ul>



<ul><li><a href="RefManualArangoErrors">Error codes and meanings</a> </li>
</ul>



