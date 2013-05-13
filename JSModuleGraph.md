# Module "graph"

 <a href="JSModuleFs">prev</a> | <a href="RefManual">home</a> | <a href="JSModuleActions">next</a> 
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


  

<a name="1JSModuleGraphIntro"></a>

## First Steps with Graphs

A Graph consists of vertices and edges. The vertex collection contains the documents forming the vertices. The edge collection contains the documents forming the edges. Together both collections form a graph. Assume that the vertex collection is called <tt>vertices</tt> and the edges collection <tt>edges</tt>, then you can build a graph using the  <tt>Graph</tt> constructor.



    arango> var Graph = require("org/arangodb/graph").Graph;
    
    arango> g1 = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")


It is possible to use different edges with the same vertices. For instance, to build a new graph with a different edge collection use



    arango> var Graph = require("org/arangodb/graph").Graph;
    
    arango> g2 = new Graph("graph", "vertices", "alternativeEdges");
    Graph("vertices", "alternativeEdges")


It is, however, impossible to use different vertices with the same edges. Edges are tied to the vertices.

<a name="1JSModuleGraphGraph"></a>

## Graph Constructors and Methods

The graph module provides basic functions dealing with graph structures. The examples assume



    arango> var Graph = require("org/arangodb/graph").Graph;
    
    arango> g = new Graph("graph", "vertices", "edges");
    Graph("graph")


<a name="1JSModuleGraphGraphConstructor"></a>
 <tt>Graph(<tt>name</tt>,  <tt>vertices</tt>,  <tt>edges</tt>) </tt>

Constructs a new graph object using the collection  <tt>vertices</tt> for all vertices and the collection  <tt>edges</tt> for all edges. Note that it is possible to construct two graphs with the same vertex set, but different edge sets.

 <tt>Graph(<tt>name</tt>) </tt>

Returns a known graph.





    arango> var Graph = require("org/arangodb/graph").Graph;
    
    arango> new Graph("graph", db.vertices, db.edges);
    Graph("graph")
    
    arango> new Graph("graph", "vertices", "edges");
    Graph("graph")
 



<a name="1JSModuleGraphGraphAddEdge"></a>
 <tt> <tt>graph</tt>.addEdge( <tt>out</tt>,  <tt>in</tt>,  <tt>id</tt>) </tt>

Creates a new edge from  <tt>out</tt> to  <tt>in</tt> and returns the edge object. The identifier  <tt>id</tt> must be a unique identifier or null.

 <tt> <tt>graph</tt>.addEdge( <tt>out</tt>,  <tt>in</tt>,  <tt>id</tt>,  <tt>label</tt>) </tt>

Creates a new edge from  <tt>out</tt> to  <tt>in</tt> with  <tt>label</tt> and returns the edge object.

 <tt> <tt>graph</tt>.addEdge( <tt>out</tt>,  <tt>in</tt>,  <tt>id</tt>,  <tt>data</tt>) </tt>

Creates a new edge and returns the edge object. The edge contains the properties defined in  <tt>data</tt>.

 <tt> <tt>graph</tt>.addEdge( <tt>out</tt>,  <tt>in</tt>,  <tt>id</tt>,  <tt>label</tt>,  <tt>data</tt>) </tt>

Creates a new edge and returns the edge object. The edge has the label  <tt>label</tt> and contains the properties defined in  <tt>data</tt>.





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> e = g.addEdge(v1, v2, 3);
    Edge(3)




    arango> e = g.addEdge(v1, v2, 4, "1->2", { name : "Emil");
    Edge(4)
 



<a name="1JSModuleGraphGraphAddVertex"></a>
 <tt> <tt>graph</tt>.addVertex( <tt>id</tt>) </tt>

Creates a new vertex and returns the vertex object. The identifier  <tt>id</tt> must be a unique identifier or null.

 <tt> <tt>graph</tt>.addVertex( <tt>id</tt>,  <tt>data</tt>) </tt>

Creates a new vertex and returns the vertex object. The vertex contains the properties defined in  <tt>data</tt>.



Without any properties:



    arango> v = g.addVertex("hugo");
    Vertex("hugo")


With given properties:



    arango> v = g.addVertex("Emil", { age : 123 });
    Vertex("Emil")
    
    arango> v.getProperty("age");
    123
 



<a name="1JSModuleGraphGraphGetEdges"></a>
 <tt> <tt>graph</tt>.getEdges() </tt>

Returns an iterator for all edges of the graph. The iterator supports the methods  <tt>hasNext</tt> and  <tt>next</tt>.





    arango> f = g.getEdges();
    [edge iterator]
    
    arango> f.hasNext();
    true
    
    arango> e = f.next();
    Edge(<graph>, "2141724:4636053")
 



<a name="1JSModuleGraphGraphGetVertex"></a>
 <tt> <tt>graph</tt>.getVertex( <tt>id</tt>) </tt>

Returns the vertex identified by  <tt>id</tt> or <tt>null</tt>.





    arango> g.addVertex(1);
    Vertex(1)
    
    arango> g.getVertex(1)
    Vertex(1)
 



<a name="1JSModuleGraphGraphGetVertices"></a>
 <tt> <tt>graph</tt>.getVertices() </tt>

Returns an iterator for all vertices of the graph. The iterator supports the methods  <tt>hasNext</tt> and  <tt>next</tt>.





    arango> f = g.getVertices();
    [vertex iterator]
    
    arango> f.hasNext();
    true
    
    arango> v = f.next();
    Vertex(18364)
 



<a name="1JSModuleGraphGraphRemoveVertex"></a>
 <tt> <tt>graph</tt>.removeVertex( <tt>vertex</tt>,  <tt>waitForSync</tt>) </tt>

Deletes the  <tt>vertex</tt> and all its edges.





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> e = g.addEdge(v1, v2, 3);
    Edge(3)
    
    arango> g.removeVertex(v1);
    
    arango> v2.edges();
    [ ]
 



<a name="1JSModuleGraphGraphRemoveEdge"></a>
 <tt> <tt>graph</tt>.removeEdge( <tt>vertex</tt>,  <tt>waitForSync</tt>) </tt>

Deletes the  <tt>edge</tt>. Note that the in and out vertices are left untouched.





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> e = g.addEdge(v1, v2, 3);
    Edge(3)
    
    arango> g.removeEdge(e);
    
    arango> v2.edges();
    [ ]
 



<a name="1JSModuleGraphGraphDrop"></a>
 <tt> <tt>graph</tt>.drop( <tt>waitForSync</tt>) </tt>

Drops the graph, the vertices, and the edges. Handle with care. 



<a name="1JSModuleGraphVertex"></a>

## Vertex Methods

<a name="1JSModuleGraphVertexAddInEdge"></a>
 <tt> <tt>vertex</tt>.addInEdge( <tt>peer</tt>,  <tt>id</tt>) </tt>

Creates a new edge from  <tt>peer</tt> to  <tt>vertex</tt> and returns the edge object. The identifier  <tt>id</tt> must be a unique identifier or null.

 <tt> <tt>vertex</tt>.addInEdge( <tt>peer</tt>,  <tt>id</tt>,  <tt>label</tt>) </tt>

Creates a new edge from  <tt>peer</tt> to  <tt>vertex</tt> with given label and returns the edge object.

 <tt> <tt>vertex</tt>.addInEdge( <tt>peer</tt>,  <tt>id</tt>,  <tt>label</tt>,  <tt>data</tt>) </tt>

Creates a new edge from  <tt>peer</tt> to  <tt>vertex</tt> with given label and properties defined in  <tt>data</tt>. Returns the edge object.





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> v1.addInEdge(v2, "2 -> 1");
    Edge("2 -> 1")
    
    arango> v1.getInEdges();
    [ Edge("2 -> 1") ]




    arango> v1.addInEdge(v2, "D", "knows", { data : 1 });
    Edge("D")
    
    arango> v1.getInEdges();
    [ Edge("K"), Edge("2 -> 1"), Edges("D") ]
 



<a name="1JSModuleGraphVertexAddOutEdge"></a>
 <tt> <tt>vertex</tt>.addOutEdge( <tt>peer</tt>) </tt>

Creates a new edge from  <tt>vertex</tt> to  <tt>peer</tt> and returns the edge object.

 <tt> <tt>vertex</tt>.addOutEdge( <tt>peer</tt>,  <tt>label</tt>) </tt>

Creates a new edge from  <tt>vertex</tt> to  <tt>peer</tt> with given  <tt>label</tt> and returns the edge object.

 <tt> <tt>vertex</tt>.addOutEdge( <tt>peer</tt>,  <tt>label</tt>,  <tt>data</tt>) </tt>

Creates a new edge from  <tt>vertex</tt> to  <tt>peer</tt> with given  <tt>label</tt> and properties defined in  <tt>data</tt>. Returns the edge object.





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> v1.addOutEdge(v2, "1->2");
    Edge("1->2")
    
    arango> v1.getOutEdges();
    [ Edge(1->2") ]




    arango> v1.addOutEdge(v2, 3, "knows");
    Edge(3)




    arango> v1.addOutEdge(v2, 4, "knows", { data : 1 });
    Edge(4)
 



<a name="1JSModuleGraphVertexEdges"></a>
 <tt> <tt>vertex</tt>.edges() </tt>

Returns a list of in- or outbound edges of the  <tt>vertex</tt>.





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(); 
    Vertex(2)
    
    arango> e = g.addEdge(v1, v2, "1->2");
    Edge("1->2")
    
    arango> v1.edges();
    [  Edge("1->2") ]
    
    arango> v2.edges();
    [  Edge("1->2") ]
 



<a name="1JSModuleGraphVertexGetId"></a>
 <tt> <tt>vertex</tt>.getId() </tt>

Returns the identifier of the  <tt>vertex</tt>. If the vertex was deleted, then <tt>undefined</tt> is returned.





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getId();
    "1"
 



<a name="1JSModuleGraphVertexGetInEdges"></a>
 <tt> <tt>vertex</tt>.getInEdges( <tt>label</tt>, ...) </tt>

Returns a list of inbound edges of the  <tt>vertex</tt> with given label(s).





    arango> v1 = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v2 = g.addVertex(2, { name : "Emil" }); 
    Vertex(2)
    
    arango> e1 = g.addEdge(v1, v2, 3, "knows");
    Edge(3)
    
    arango> e2 = g.addEdge(v1, v2, 4, "hates");
    Edge(4)
    
    arango> v2.getInEdges();
    [ Edge(3), Edge(4) ]
    
    arango> v2.getInEdges("knows");
    [ Edge(3) ]
    
    arango> v2.getInEdges("hates");
    [ Edge(4) ]
    
    arango> v2.getInEdges("knows", "hates");
    [ Edge(3), Edge(4) ]
 



<a name="1JSModuleGraphVertexGetOutEdges"></a>
 <tt> <tt>vertex</tt>.getOutEdges( <tt>label</tt>, ...) </tt>

Returns a list of outbound edges of the  <tt>vertex</tt> with given label(s).





    arango> v1 = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v2 = g.addVertex(2, { name : "Emil" }); 
    Vertex(2)
    
    arango> e1 = g.addEdge(v1, v2, 3, "knows");
    Edge(3)
    
    arango> e2 = g.addEdge(v1, v2, 4, "hates");
    Edge(4)
    
    arango> v1.getInEdges();
    [ Edge(3), Edge(4) ]
    
    arango> v1.getInEdges("knows");
    [ Edge(3) ]
    
    arango> v1.getInEdges("hates");
    [ Edge(4) ]
    
    arango> v1.getInEdges("knows", "hates");
    [ Edge(3), Edge(4) ]
 



<a name="1JSModuleGraphVertexGetEdges"></a>
 <tt> <tt>vertex</tt>.getEdges( <tt>label</tt>, ...) </tt>

Returns a list of in- or outbound edges of the  <tt>vertex</tt> with given label(s). 



<a name="1JSModuleGraphVertexGetProperty"></a>
 <tt> <tt>vertex</tt>.getProperty( <tt>name</tt>) </tt>

Returns the property  <tt>name</tt> a  <tt>vertex</tt>.





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getProperty("name");
    Hugo
 



<a name="1JSModuleGraphVertexGetPropertyKeys"></a>
 <tt> <tt>vertex</tt>.getPropertyKeys() </tt>

Returns all propety names a  <tt>vertex</tt>.





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getPropertyKeys();
    [ "name" ]
    
    arango> v.setProperty("email", "hugo@hugo.de");
    "hugo@hugo.de"
    
    arango> v.getPropertyKeys();
    [ "name", "email" ]
 



<a name="1JSModuleGraphVertexProperties"></a>
 <tt> <tt>vertex</tt>.properties() </tt>

Returns all properties and their values of a  <tt>vertex</tt>





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.properties();
    { name : "Hugo" }
 



<a name="1JSModuleGraphVertexSetProperty"></a>
 <tt> <tt>vertex</tt>.setProperty( <tt>name</tt>,  <tt>value</tt>) </tt>

Changes or sets the property  <tt>name</tt> a  <tt>vertex</tt> to  <tt>value</tt>.





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getProperty("name");
    "Hugo"
    
    arango> v.setProperty("name", "Emil");
    "Emil"
    
    arango> v.getProperty("name");
    "Emil"
 



<a name="1JSModuleGraphEdge"></a>

## Edge Methods

<a name="1JSModuleGraphEdgeGetId"></a>
 <tt> <tt>edge</tt>.getId() </tt>

Returns the identifier of the  <tt>edge</tt>.





    arango> v = g.addVertex("v");
    Vertex("v")
    
    arango> e = g.addEdge(v, v, 1, "self");
    Edge(1)
    
    arango> e.getId();
    1
 



<a name="1JSModuleGraphEdgeGetInVertex"></a>
 <tt> <tt>edge</tt>.getInVertex() </tt>

Returns the vertex at the head of the  <tt>edge</tt>.





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango> e.getInVertex();
    Vertex(1)
 



<a name="1JSModuleGraphEdgeGetLabel"></a>
 <tt> <tt>edge</tt>.getLabel() </tt>

Returns the label of the  <tt>edge</tt>.





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango> e.getLabel();
    knows
 



<a name="1JSModuleGraphEdgeGetOutVertex"></a>
 <tt> <tt>edge</tt>.getOutVertex() </tt>

Returns the vertex at the tail of the  <tt>edge</tt>.





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango> e.getOutVertex();
    Vertex(1)
 



<a name="1JSModuleGraphEdgeGetPeerVertex"></a>
 <tt> <tt>edge</tt>.getPeerVertex( <tt>vertex</tt>) </tt>

Returns the peer vertex of the  <tt>edge</tt> and the  <tt>vertex</tt>.



<pre>arango&gt; v1 = g.addVertex("1");
Vertex("1")

arango&gt; v2 = g.addVertex("2");
Vertex("2")

arango&gt; e = g.addEdge(v1, v2, "1-&gt;2", "knows");
Edge("1-&gt;2")

arango&gt; e.getPeerVertex(v1);
Vertex(2)
</pre> 



<a name="1JSModuleGraphEdgeGetProperty"></a>
 <tt> <tt>edge</tt>.getProperty( <tt>name</tt>) </tt>

Returns the property  <tt>name</tt> an  <tt>edge</tt>.





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self", { "weight" : 10 });
    Edge(2)
    
    arango> e.getProperty("weight");
    10
 



<a name="1JSModuleGraphEdgeGetPropertyKeys"></a>
 <tt> <tt>edge</tt>.getPropertyKeys() </tt>

Returns all propety names an  <tt>edge</tt>.





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self", { weight: 10 })
    Edge(2)
    
    arango> e.getPropertyKeys()
    [ "weight" ]
    
    arango> e.setProperty("name", "Hugo");
    Hugo
    
    arango> e.getPropertyKeys()
    [ "weight", "name" ]
 



<a name="1JSModuleGraphEdgeProperties"></a>
 <tt> <tt>edge</tt>.properties() </tt>

Returns all properties and their values of an  <tt>edge</tt>





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango> e.properties();
    { "weight" : 10 }
 



<a name="1JSModuleGraphEdgeSetProperty"></a>
 <tt> <tt>edge</tt>.setProperty( <tt>name</tt>,  <tt>value</tt>) </tt>

Changes or sets the property  <tt>name</tt> an  <tt>edges</tt> to  <tt>value</tt>.





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self", { weight: 10 })
    Edge(2)
    
    arango> e.getPropert("weight")
    10
    
    arango> e.setProperty("weight", 20);
    20
    
    arango> e.getPropert("weight")
    20
 

 


