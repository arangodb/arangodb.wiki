# Module "graph"

The graph module provides basic functions dealing with graph structures. The examples assume

    arango> var Graph = require("graph").Graph;
    
    arango> g = new Graph("graph", "vertices", "edges");
    Graph("graph")


<hr>

 <ol><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraph">Graph Constructors and Methods</a> <ol><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphAddEdge">Graph.addEdge</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphAddVertex">Graph.addVertex</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphConstructor">Graph constructor</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertex">Graph.getEdges</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertex">Graph.getVertex</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertices">Graph.getVertices</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphRemoveEdge">Graph.removeEdge</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphRemoveVertex">Graph.removeVertex</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphGraphDrop">Graph.drop</a> </li></ol>
</li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertex">Vertex Methods</a> <ol><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexAddInEdge">Vertex.addInEdge</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexAddOutEdge">Vertex.addOutEdge</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexEdges">Vertex.edges</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetId">Vertex.getId</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetInEdges">Vertex.getInEdges</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetOutEdges">Vertex.getOutEdges</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetProperty">Vertex.getProperty</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetPropertyKeys">Vertex.getPropertyKeys</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexProperties">Vertex.properties</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphVertexSetProperty">Vertex.setProperty</a> </li></ol>
</li><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdge">Edge Methods</a> <ol><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetId">Edge.getId</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetInVertex">Edge.getInVertex</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetLabel">Edge.getLabel</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetOutVertex">Edge.getOutVertex</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetProperty">Edge.getProperty</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetPropertyKeys">Edge.getPropertyKeys</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeProperties">Edge.properties</a> </li><li><a href="JSModuleGraph#wiki-1JSModuleGraphEdgeSetProperty">Edge.setProperty</a> </li></ol>
</li></ol>



 <hr>



<a name="1JSModuleGraphGraph"></a>

## Graph Constructors and Methods

<a name="1JSModuleGraphGraphConstructor"></a>
 <hr>

<tt>&lt;b>Graph(<em>name</em>, <em>vertices</em>, <em>edges</em>)</b></tt><hr>

 Constructs a new graph object using the collection <em>vertices</em> for all vertices and the collection <em>edges</em> for all edges. Note that it is possible to construct two graphs with the same vertex set, but different edge sets.

<hr>

<tt>&lt;b>Graph(<em>name</em>)</b></tt><hr>

 Returns a known graph.

<b>Examples</b>



    arango> var Graph = require("graph").Graph;
    
    arango> new Graph("graph", db.vertices, edges.edges);
    Graph("graph")
    
    arango> new Graph("graph", "vertices", "edges");
    Graph("graph")
 


 <hr>



<a name="1JSModuleGraphGraphAddEdge"></a>
 <hr>

<tt>&lt;b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>id</em>)</b></tt><hr>

 Creates a new edge from <em>out</em> to <em>in</em> and returns the edge object. The identifier <em>id</em> must be a unique identifier or null.

<hr>

<tt>&lt;b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>id</em>, <em>label</em>)</b></tt><hr>

 Creates a new edge from <em>out</em> to <em>in</em> with <em>label</em> and returns the edge object.

<hr>

<tt>&lt;b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>id</em>, <em>data</em>)</b></tt><hr>

 Creates a new edge and returns the edge object. The edge contains the properties defined in <em>data</em>.

<hr>

<tt>&lt;b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>id</em>, <em>label</em>, <em>data</em>)</b></tt><hr>

 Creates a new edge and returns the edge object. The edge has the label <em>label</em> and contains the properties defined in <em>data</em>.

<b>Examples</b>



    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> e = g.addEdge(v1, v2, 3);
    Edge(3)


    arango> e = g.addEdge(v1, v2, 4, "1->2", { name : "Emil");
    Edge(4)
 


 <hr>



<a name="1JSModuleGraphGraphAddVertex"></a>
 <hr>

<tt>&lt;b><em>graph</em>.addVertex(<em>id</em>)</b></tt><hr>

 Creates a new vertex and returns the vertex object. The identifier <em>id</em> must be a unique identifier or null.

<hr>

<tt>&lt;b><em>graph</em>.addVertex(<em>id</em>, <em>data</em>)</b></tt><hr>

 Creates a new vertex and returns the vertex object. The vertex contains the properties defined in <em>data</em>.

<b>Examples</b>



Without any properties:

    arango> v = g.addVertex("hugo");
    Vertex("hugo")


With given properties:

    arango> v = g.addVertex("Emil", { age : 123 });
    Vertex("Emil")
    
    arango> v.getProperty("age");
    123
 


 <hr>



<a name="1JSModuleGraphGraphGetEdges"></a>
 <hr>

<tt>&lt;b><em>graph</em>.getEdges()</b></tt><hr>

 Returns an iterator for all edges of the graph. The iterator supports the methods <tt>hasNext</tt> and <tt>next</tt>.

<b>Examples</b>



    arango> f = g.getEdges();
    [edge iterator]
    
    arango> f.hasNext();
    true
    
    arango> e = f.next();
    Edge(<graph>, "2141724:4636053")
 


 <hr>



<a name="1JSModuleGraphGraphGetVertex"></a>
 <hr>

<tt>&lt;b><em>graph</em>.getVertex(<em>id</em>)</b></tt><hr>

 Returns the vertex identified by <em>id</em> or <tt>null</tt>.

<b>Examples</b>



    arango> g.addVertex(1);
    Vertex(1)
    
    arango> g.getVertex(1)
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphGraphGetVertices"></a>
 <hr>

<tt>&lt;b><em>graph</em>.getVertices()</b></tt><hr>

 Returns an iterator for all vertices of the graph. The iterator supports the methods <tt>hasNext</tt> and <tt>next</tt>.

<b>Examples</b>



    arango> f = g.getVertices();
    [vertex iterator]
    
    arango> f.hasNext();
    true
    
    arango> v = f.next();
    Vertex(18364)
 


 <hr>



<a name="1JSModuleGraphGraphRemoveVertex"></a>
 <hr>

<tt>&lt;b><em>graph</em>.removeVertex(<em>vertex</em>)</b></tt><hr>

 Deletes the <em>vertex</em> and all its edges.

<b>Examples</b>



    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> e = g.addEdge(v1, v2, 3);
    Edge(3)
    
    arango> g.removeVertex(v1);
    
    arango> v2.edges();
    [ ]
 


 <hr>



<a name="1JSModuleGraphGraphRemoveEdge"></a>
 <hr>

<tt>&lt;b><em>graph</em>.removeEdge(<em>vertex</em>)</b></tt><hr>

 Deletes the <em>edge</em>. Note that the in and out vertices are left untouched.

<b>Examples</b>



    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> e = g.addEdge(v1, v2, 3);
    Edge(3)
    
    arango> g.removeEdge(e);
    
    arango> v2.edges();
    [ ]
 


 <hr>



<a name="1JSModuleGraphGraphDrop"></a>
 <hr>

<tt>&lt;b><em>graph</em>.drop()</b></tt><hr>

 Drops the graph, the vertices, and the edges. Handle with care. 




<a name="1JSModuleGraphVertex"></a>

## Vertex Methods

<a name="1JSModuleGraphVertexAddInEdge"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.addInEdge(<em>peer</em>, <em>id</em>)</b></tt><hr>

 Creates a new edge from <em>peer</em> to <em>vertex</em> and returns the edge object. The identifier <em>id</em> must be a unique identifier or null.

<hr>

<tt>&lt;b><em>vertex</em>.addInEdge(<em>peer</em>, <em>id</em>, <em>label</em>)</b></tt><hr>

 Creates a new edge from <em>peer</em> to <em>vertex</em> with given label and returns the edge object.

<hr>

<tt>&lt;b><em>vertex</em>.addInEdge(<em>peer</em>, <em>id</em>, <em>label</em>, <em>data</em>)</b></tt><hr>

 Creates a new edge from <em>peer</em> to <em>vertex</em> with given label and properties defined in <em>data</em>. Returns the edge object.

<b>Examples</b>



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
 


 <hr>



<a name="1JSModuleGraphVertexAddOutEdge"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.addOutEdge(<em>peer</em>)</b></tt><hr>

 Creates a new edge from <em>vertex</em> to <em>peer</em> and returns the edge object.

<hr>

<tt>&lt;b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>)</b></tt><hr>

 Creates a new edge from <em>vertex</em> to <em>peer</em> with given <em>label</em> and returns the edge object.

<hr>

<tt>&lt;b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>, <em>data</em>)</b></tt><hr>

 Creates a new edge from <em>vertex</em> to <em>peer</em> with given <em>label</em> and properties defined in <em>data</em>. Returns the edge object.

<b>Examples</b>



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
 


 <hr>



<a name="1JSModuleGraphVertexEdges"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.edges()</b></tt><hr>

 Returns a list of in- or outbound edges of the <em>vertex</em>.

<b>Examples</b>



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
 


 <hr>



<a name="1JSModuleGraphVertexGetId"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.getId()</b></tt><hr>

 Returns the identifier of the <em>vertex</em>. If the vertex was deleted, then <tt>undefined</tt> is returned.

<b>Examples</b>



    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getId();
    "1"
 


 <hr>



<a name="1JSModuleGraphVertexGetInEdges"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.getInEdges(<em>label</em>, ...)</b></tt><hr>

 Returns a list of inbound edges of the <em>vertex</em> with given label(s).

<b>Examples</b>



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
 


 <hr>



<a name="1JSModuleGraphVertexGetOutEdges"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.getOutEdges(<em>label</em>, ...)</b></tt><hr>

 Returns a list of outbound edges of the <em>vertex</em> with given label(s).

<b>Examples</b>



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
 


 <hr>



<a name="1JSModuleGraphVertexGetProperty"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.getProperty(<em>name</em>)</b></tt><hr>

 Returns the property <em>name</em> a <em>vertex</em>.

<b>Examples</b>



    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getProperty("name");
    Hugo
 


 <hr>



<a name="1JSModuleGraphVertexGetPropertyKeys"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.getPropertyKeys()</b></tt><hr>

 Returns all propety names a <em>vertex</em>.

<b>Examples</b>



    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getPropertyKeys();
    [ "name" ]
    
    arango> v.setProperty("email", "hugo@hugo.de");
    "hugo@hugo.de"
    
    arango> v.getPropertyKeys();
    [ "name", "email" ]
 


 <hr>



<a name="1JSModuleGraphVertexProperties"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.properties()</b></tt><hr>

 Returns all properties and their values of a <em>vertex</em>

<b>Examples</b>



    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.properties();
    { name : "Hugo" }
 


 <hr>



<a name="1JSModuleGraphVertexSetProperty"></a>
 <hr>

<tt>&lt;b><em>vertex</em>.setProperty(<em>name</em>, <em>value</em>)</b></tt><hr>

 Changes or sets the property <em>name</em> a <em>vertex</em> to <em>value</em>.

<b>Examples</b>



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
 <hr>

<tt>&lt;b><em>edge</em>.getId()</b></tt><hr>

 Returns the identifier of the <em>edge</em>.

<b>Examples</b>



    arango> v = g.addVertex("v");
    Vertex("v")
    
    arango> e = g.addEdge(v, v, 1, "self");
    Edge(1)
    
    arango> e.getId();
    1
 


 <hr>



<a name="1JSModuleGraphEdgeGetInVertex"></a>
 <hr>

<tt>&lt;b><em>edge</em>.getInVertex()</b></tt><hr>

 Returns the vertex at the head of the <em>edge</em>.

<b>Examples</b>



    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango> e.getInVertex();
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphEdgeGetLabel"></a>
 <hr>

<tt>&lt;b><em>edge</em>.getLabel()</b></tt><hr>

 Returns the label of the <em>edge</em>.

<b>Examples</b>



    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango> e.getLabel();
    knows
 


 <hr>



<a name="1JSModuleGraphEdgeGetOutVertex"></a>
 <hr>

<tt>&lt;b><em>edge</em>.getOutVertex()</b></tt><hr>

 Returns the vertex at the tail of the <em>edge</em>.

<b>Examples</b>



    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango> e.getOutVertex();
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphEdgeGetProperty"></a>
 <hr>

<tt>&lt;b><em>edge</em>.getProperty(<em>name</em>)</b></tt><hr>

 Returns the property <em>name</em> an <em>edge</em>.

<b>Examples</b>



    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self", { "weight" : 10 });
    Edge(2)
    
    arango> e.getProperty("weight");
    10
 


 <hr>



<a name="1JSModuleGraphEdgeGetPropertyKeys"></a>
 <hr>

<tt>&lt;b><em>edge</em>.getPropertyKeys()</b></tt><hr>

 Returns all propety names an <em>edge</em>.

<b>Examples</b>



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
 


 <hr>



<a name="1JSModuleGraphEdgeProperties"></a>
 <hr>

<tt>&lt;b><em>edge</em>.properties()</b></tt><hr>

 Returns all properties and their values of an <em>edge</em>

<b>Examples</b>



    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango> e.properties();
    { "weight" : 10 }
 


 <hr>



<a name="1JSModuleGraphEdgeSetProperty"></a>
 <hr>

<tt>&lt;b><em>edge</em>.setProperty(<em>name</em>, <em>value</em>)</b></tt><hr>

 Changes or sets the property <em>name</em> an <em>edges</em> to <em>value</em>.

<b>Examples</b>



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
 


 


