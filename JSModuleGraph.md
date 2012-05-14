# Module "graph"

The graph module provides basic functions dealing with graph structures. The examples assume

    arango&gt; var Graph = require("graph").Graph;
    
    arango&gt; g = new Graph("graph", "vertices", "edges");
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
<b>Graph(<em>name</em>, <em>vertices</em>, <em>edges</em>)</b>

Constructs a new graph object using the collection <em>vertices</em> for all vertices and the collection <em>edges</em> for all edges. Note that it is possible to construct two graphs with the same vertex set, but different edge sets.

<b>Graph(<em>name</em>)</b>

Returns a known graph.

<b>Examples</b>



    arango&gt; var Graph = require("graph").Graph;
    
    arango&gt; new Graph("graph", db.vertices, edges.edges);
    Graph("graph")
    
    arango&gt; new Graph("graph", "vertices", "edges");
    Graph("graph")
 


 <hr>



<a name="1JSModuleGraphGraphAddEdge"></a>
<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>id</em>)</b>

Creates a new edge from <em>out</em> to <em>in</em> and returns the edge object. The identifier <em>id</em> must be a unique identifier or null.

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>id</em>, <em>label</em>)</b>

Creates a new edge from <em>out</em> to <em>in</em> with <em>label</em> and returns the edge object.

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>id</em>, <em>data</em>)</b>

Creates a new edge and returns the edge object. The edge contains the properties defined in <em>data</em>.

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>id</em>, <em>label</em>, <em>data</em>)</b>

Creates a new edge and returns the edge object. The edge has the label <em>label</em> and contains the properties defined in <em>data</em>.

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1);
    Vertex(1)
    
    arango&gt; v2 = g.addVertex(2);
    Vertex(2)
    
    arango&gt; e = g.addEdge(v1, v2, 3);
    Edge(3)


    arango&gt; e = g.addEdge(v1, v2, 4, "1-&gt;2", { name : "Emil");
    Edge(4)
 


 <hr>



<a name="1JSModuleGraphGraphAddVertex"></a>
<b><em>graph</em>.addVertex(<em>id</em>)</b>

Creates a new vertex and returns the vertex object. The identifier <em>id</em> must be a unique identifier or null.

<b><em>graph</em>.addVertex(<em>id</em>, <em>data</em>)</b>

Creates a new vertex and returns the vertex object. The vertex contains the properties defined in <em>data</em>.

<b>Examples</b>



Without any properties:

    arango&gt; v = g.addVertex("hugo");
    Vertex("hugo")


With given properties:

    arango&gt; v = g.addVertex("Emil", { age : 123 });
    Vertex("Emil")
    
    arango&gt; v.getProperty("age");
    123
 


 <hr>



<a name="1JSModuleGraphGraphGetEdges"></a>
<b><em>graph</em>.getEdges()</b>

Returns an iterator for all edges of the graph. The iterator supports the methods <tt>hasNext</tt> and <tt>next</tt>.

<b>Examples</b>



    arango&gt; f = g.getEdges();
    [edge iterator]
    
    arango&gt; f.hasNext();
    true
    
    arango&gt; e = f.next();
    Edge(&lt;graph&gt;, "2141724:4636053")
 


 <hr>



<a name="1JSModuleGraphGraphGetVertex"></a>
<b><em>graph</em>.getVertex(<em>id</em>)</b>

Returns the vertex identified by <em>id</em> or <tt>null</tt>.

<b>Examples</b>



    arango&gt; g.addVertex(1);
    Vertex(1)
    
    arango&gt; g.getVertex(1)
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphGraphGetVertices"></a>
<b><em>graph</em>.getVertices()</b>

Returns an iterator for all vertices of the graph. The iterator supports the methods <tt>hasNext</tt> and <tt>next</tt>.

<b>Examples</b>



    arango&gt; f = g.getVertices();
    [vertex iterator]
    
    arango&gt; f.hasNext();
    true
    
    arango&gt; v = f.next();
    Vertex(18364)
 


 <hr>



<a name="1JSModuleGraphGraphRemoveVertex"></a>
<b><em>graph</em>.removeVertex(<em>vertex</em>)</b>

Deletes the <em>vertex</em> and all its edges.

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1);
    Vertex(1)
    
    arango&gt; v2 = g.addVertex(2);
    Vertex(2)
    
    arango&gt; e = g.addEdge(v1, v2, 3);
    Edge(3)
    
    arango&gt; g.removeVertex(v1);
    
    arango&gt; v2.edges();
    [ ]
 


 <hr>



<a name="1JSModuleGraphGraphRemoveEdge"></a>
<b><em>graph</em>.removeEdge(<em>vertex</em>)</b>

Deletes the <em>edge</em>. Note that the in and out vertices are left untouched.

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1);
    Vertex(1)
    
    arango&gt; v2 = g.addVertex(2);
    Vertex(2)
    
    arango&gt; e = g.addEdge(v1, v2, 3);
    Edge(3)
    
    arango&gt; g.removeEdge(e);
    
    arango&gt; v2.edges();
    [ ]
 


 <hr>



<a name="1JSModuleGraphGraphDrop"></a>
<b><em>graph</em>.drop()</b>

Drops the graph, the vertices, and the edges. Handle with care. 




<a name="1JSModuleGraphVertex"></a>

## Vertex Methods

<a name="1JSModuleGraphVertexAddInEdge"></a>
<b><em>vertex</em>.addInEdge(<em>peer</em>, <em>id</em>)</b>

Creates a new edge from <em>peer</em> to <em>vertex</em> and returns the edge object. The identifier <em>id</em> must be a unique identifier or null.

<b><em>vertex</em>.addInEdge(<em>peer</em>, <em>id</em>, <em>label</em>)</b>

Creates a new edge from <em>peer</em> to <em>vertex</em> with given label and returns the edge object.

<b><em>vertex</em>.addInEdge(<em>peer</em>, <em>id</em>, <em>label</em>, <em>data</em>)</b>

Creates a new edge from <em>peer</em> to <em>vertex</em> with given label and properties defined in <em>data</em>. Returns the edge object.

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1);
    Vertex(1)
    
    arango&gt; v2 = g.addVertex(2);
    Vertex(2)
    
    arango&gt; v1.addInEdge(v2, "2 -&gt; 1");
    Edge("2 -&gt; 1")
    
    arango&gt; v1.getInEdges();
    [ Edge("2 -&gt; 1") ]


    arango&gt; v1.addInEdge(v2, "D", "knows", { data : 1 });
    Edge("D")
    
    arango&gt; v1.getInEdges();
    [ Edge("K"), Edge("2 -&gt; 1"), Edges("D") ]
 


 <hr>



<a name="1JSModuleGraphVertexAddOutEdge"></a>
<b><em>vertex</em>.addOutEdge(<em>peer</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> and returns the edge object.

<b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> with given <em>label</em> and returns the edge object.

<b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>, <em>data</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> with given <em>label</em> and properties defined in <em>data</em>. Returns the edge object.

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1);
    Vertex(1)
    
    arango&gt; v2 = g.addVertex(2);
    Vertex(2)
    
    arango&gt; v1.addOutEdge(v2, "1-&gt;2");
    Edge("1-&gt;2")
    
    arango&gt; v1.getOutEdges();
    [ Edge(1-&gt;2") ]


    arango&gt; v1.addOutEdge(v2, 3, "knows");
    Edge(3)


    arango&gt; v1.addOutEdge(v2, 4, "knows", { data : 1 });
    Edge(4)
 


 <hr>



<a name="1JSModuleGraphVertexEdges"></a>
<b><em>vertex</em>.edges()</b>

Returns a list of in- or outbound edges of the <em>vertex</em>.

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1);
    Vertex(1)
    
    arango&gt; v2 = g.addVertex(); 
    Vertex(2)
    
    arango&gt; e = g.addEdge(v1, v2, "1-&gt;2");
    Edge("1-&gt;2")
    
    arango&gt; v1.edges();
    [  Edge("1-&gt;2") ]
    
    arango&gt; v2.edges();
    [  Edge("1-&gt;2") ]
 


 <hr>



<a name="1JSModuleGraphVertexGetId"></a>
<b><em>vertex</em>.getId()</b>

Returns the identifier of the <em>vertex</em>. If the vertex was deleted, then <tt>undefined</tt> is returned.

<b>Examples</b>



    arango&gt; v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango&gt; v.getId();
    "1"
 


 <hr>



<a name="1JSModuleGraphVertexGetInEdges"></a>
<b><em>vertex</em>.getInEdges(<em>label</em>, ...)</b>

Returns a list of inbound edges of the <em>vertex</em> with given label(s).

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango&gt; v2 = g.addVertex(2, { name : "Emil" }); 
    Vertex(2)
    
    arango&gt; e1 = g.addEdge(v1, v2, 3, "knows");
    Edge(3)
    
    arango&gt; e2 = g.addEdge(v1, v2, 4, "hates");
    Edge(4)
    
    arango&gt; v2.getInEdges();
    [ Edge(3), Edge(4) ]
    
    arango&gt; v2.getInEdges("knows");
    [ Edge(3) ]
    
    arango&gt; v2.getInEdges("hates");
    [ Edge(4) ]
    
    arango&gt; v2.getInEdges("knows", "hates");
    [ Edge(3), Edge(4) ]
 


 <hr>



<a name="1JSModuleGraphVertexGetOutEdges"></a>
<b><em>vertex</em>.getOutEdges(<em>label</em>, ...)</b>

Returns a list of outbound edges of the <em>vertex</em> with given label(s).

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango&gt; v2 = g.addVertex(2, { name : "Emil" }); 
    Vertex(2)
    
    arango&gt; e1 = g.addEdge(v1, v2, 3, "knows");
    Edge(3)
    
    arango&gt; e2 = g.addEdge(v1, v2, 4, "hates");
    Edge(4)
    
    arango&gt; v1.getInEdges();
    [ Edge(3), Edge(4) ]
    
    arango&gt; v1.getInEdges("knows");
    [ Edge(3) ]
    
    arango&gt; v1.getInEdges("hates");
    [ Edge(4) ]
    
    arango&gt; v1.getInEdges("knows", "hates");
    [ Edge(3), Edge(4) ]
 


 <hr>



<a name="1JSModuleGraphVertexGetProperty"></a>
<b><em>vertex</em>.getProperty(<em>name</em>)</b>

Returns the property <em>name</em> a <em>vertex</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango&gt; v.getProperty("name");
    Hugo
 


 <hr>



<a name="1JSModuleGraphVertexGetPropertyKeys"></a>
<b><em>vertex</em>.getPropertyKeys()</b>

Returns all propety names a <em>vertex</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango&gt; v.getPropertyKeys();
    [ "name" ]
    
    arango&gt; v.setProperty("email", "hugo@hugo.de");
    "hugo@hugo.de"
    
    arango&gt; v.getPropertyKeys();
    [ "name", "email" ]
 


 <hr>



<a name="1JSModuleGraphVertexProperties"></a>
<b><em>vertex</em>.properties()</b>

Returns all properties and their values of a <em>vertex</em>

<b>Examples</b>



    arango&gt; v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango&gt; v.properties();
    { name : "Hugo" }
 


 <hr>



<a name="1JSModuleGraphVertexSetProperty"></a>
<b><em>vertex</em>.setProperty(<em>name</em>, <em>value</em>)</b>

Changes or sets the property <em>name</em> a <em>vertex</em> to <em>value</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango&gt; v.getProperty("name");
    "Hugo"
    
    arango&gt; v.setProperty("name", "Emil");
    "Emil"
    
    arango&gt; v.getProperty("name");
    "Emil"
 




<a name="1JSModuleGraphEdge"></a>

## Edge Methods

<a name="1JSModuleGraphEdgeGetId"></a>
<b><em>edge</em>.getId()</b>

Returns the identifier of the <em>edge</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex("v");
    Vertex("v")
    
    arango&gt; e = g.addEdge(v, v, 1, "self");
    Edge(1)
    
    arango&gt; e.getId();
    1
 


 <hr>



<a name="1JSModuleGraphEdgeGetInVertex"></a>
<b><em>edge</em>.getInVertex()</b>

Returns the vertex at the head of the <em>edge</em>.

<b>Examples</b>



    arango&gt; v1 = g.addVertex(1);
    Vertex(1)
    
    arango&gt; e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango&gt; e.getInVertex();
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphEdgeGetLabel"></a>
<b><em>edge</em>.getLabel()</b>

Returns the label of the <em>edge</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex(1);
    Vertex(1)
    
    arango&gt; e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango&gt; e.getLabel();
    knows
 


 <hr>



<a name="1JSModuleGraphEdgeGetOutVertex"></a>
<b><em>edge</em>.getOutVertex()</b>

Returns the vertex at the tail of the <em>edge</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex(1);
    Vertex(1)
    
    arango&gt; e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango&gt; e.getOutVertex();
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphEdgeGetProperty"></a>
<b><em>edge</em>.getProperty(<em>name</em>)</b>

Returns the property <em>name</em> an <em>edge</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex(1);
    Vertex(1)
    
    arango&gt; e = g.addEdge(v, v, 2, "self", { "weight" : 10 });
    Edge(2)
    
    arango&gt; e.getProperty("weight");
    10
 


 <hr>



<a name="1JSModuleGraphEdgeGetPropertyKeys"></a>
<b><em>edge</em>.getPropertyKeys()</b>

Returns all propety names an <em>edge</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex(1);
    Vertex(1)
    
    arango&gt; e = g.addEdge(v, v, 2, "self", { weight: 10 })
    Edge(2)
    
    arango&gt; e.getPropertyKeys()
    [ "weight" ]
    
    arango&gt; e.setProperty("name", "Hugo");
    Hugo
    
    arango&gt; e.getPropertyKeys()
    [ "weight", "name" ]
 


 <hr>



<a name="1JSModuleGraphEdgeProperties"></a>
<b><em>edge</em>.properties()</b>

Returns all properties and their values of an <em>edge</em>

<b>Examples</b>



    arango&gt; v = g.addVertex(1);
    Vertex(1)
    
    arango&gt; e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango&gt; e.properties();
    { "weight" : 10 }
 


 <hr>



<a name="1JSModuleGraphEdgeSetProperty"></a>
<b><em>edge</em>.setProperty(<em>name</em>, <em>value</em>)</b>

Changes or sets the property <em>name</em> an <em>edges</em> to <em>value</em>.

<b>Examples</b>



    arango&gt; v = g.addVertex(1);
    Vertex(1)
    
    arango&gt; e = g.addEdge(v, v, 2, "self", { weight: 10 })
    Edge(2)
    
    arango&gt; e.getPropert("weight")
    10
    
    arango&gt; e.setProperty("weight", 20);
    20
    
    arango&gt; e.getPropert("weight")
    20
 


 


