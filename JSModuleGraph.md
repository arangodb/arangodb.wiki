# Module "graph"

The graph module provides basic functions dealing with graph structures. It exports the constructors for Graph, Vertex, and Edge. In the following examples, we assume the following

    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")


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



    avocado> var Graph = require("graph").Graph;
    
    avocado> new Graph("graph", db.vertices, edges.edges);
    Graph("vertices", "edges")
    
    avocado> new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
 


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



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:2310672")
    
    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:2310673")
    
    avocado> e = g.addEdge(v1, v2);
    Edge(<graph>, "3999653:5570857")


    avocado> e = g.addEdge(v1, v2, null, "knows");
    Edge(<graph>, "3999653:5570857")
    
    avocado> e.getLabel();
    knows


    avocado> e = g.addEdge(v1, v2, null, "", { name : "Emil");
    Edge(<graph>, "3999653:5570857")
    
    avocado> e.getProperty("name");
    Emil


    avocado> e = g.addEdge(v1, v2, null, "knows", { weight : 10 });
    Edge(<graph>, "3999653:5570857")
    
    avocado> e.getLabel();
    knows
    
    avocado> e.getProperty(e, "weight");
    10
 


 <hr>



<a name="1JSModuleGraphGraphAddVertex"></a>
<b><em>graph</em>.addVertex(<em>id</em>)</b>

Creates a new vertex and returns the vertex object. The identifier <em>id</em> must be a unique identifier or null.

<b><em>graph</em>.addVertex(<em>id</em>, <em>data</em>)</b>

Creates a new vertex and returns the vertex object. The vertex contains the properties defined in <em>data</em>.

<b>Examples</b>



Without any properties:

    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v = g.addVertex("hugo");
    Vertex("hugo")


With given properties:

    avocado> v = g.addVertex("Emil", { age : 123 });
    Vertex("Emil")
    
    avocado> v.getProperty("age");
    123
 


 <hr>



<a name="1JSModuleGraphGraphGetEdges"></a>
<b><em>graph</em>.getEdges()</b>

Returns an iterator for all edges of the graph. The iterator supports the methods <tt>hasNext</tt> and <tt>next</tt>.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> f = g.getEdges();
    [edge iterator]
    
    avocado> f.hasNext();
    true
    
    avocado> e = f.next();
    Edge(<graph>, "2141724:4636053")
 


 <hr>



<a name="1JSModuleGraphGraphGetVertex"></a>
<b><em>graph</em>.getVertex(<em>id</em>)</b>

Returns the vertex identified by <em>id</em> or <tt>null</tt>.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> g.addVertex(1);
    Vertex(1)
    
    avocado> g.getVertex(1)
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphGraphGetVertices"></a>
<b><em>graph</em>.getVertices()</b>

Returns an iterator for all vertices of the graph. The iterator supports the methods <tt>hasNext</tt> and <tt>next</tt>.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> f = g.getVertices();
    [vertex iterator]
    
    avocado> f.hasNext();
    true
    
    avocado> v = f.next();
    Vertex(18364)
 


 <hr>



<a name="1JSModuleGraphGraphRemoveVertex"></a>
<b><em>graph</em>.removeVertex(<em>vertex</em>)</b>

Deletes the <em>vertex</em> and all its edges.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v1 = g.addVertex();
    Vertex(<graph>, "179962:10521976")
    
    avocado> v2 = g.addVertex();
    Vertex(<graph>, "179962:10653048")
    
    avocado> e = g.addEdge(v1, v2);
    Edge(<graph>, "2141724:10784120")
    
    avocado> g.removeVertex(v1);
    
    avocado> v2.edges();
    [ ]
 


 <hr>



<a name="1JSModuleGraphGraphRemoveEdge"></a>
<b><em>graph</em>.removeEdge(<em>vertex</em>)</b>

Deletes the <em>edge</em>. Note that the in and out vertices are left untouched.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v1 = g.addVertex();
    Vertex(<graph>, "179962:10521976")
    
    avocado> v2 = g.addVertex();
    Vertex(<graph>, "179962:10653048")
    
    avocado> e = g.addEdge(v1, v2);
    Edge(<graph>, "2141724:10784120")
    
    avocado> g.removeEdge(e);
    
    avocado> v2.edges();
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



    avocado> v1 = g.addVertex(1);
    Vertex(1)
    
    avocado> v2 = g.addVertex(2);
    Vertex(2)
    
    avocado> v1.addInEdge(v2, null, "2 -> 1");
    Edge("2 -> 1")
    
    avocado> v1.getInEdges();
    [ Edge("2 -> 1") ]


    avocado> v1.addInEdge(v2, "K", "knows");
    Edge("K")
    
    avocado> v1.getInEdges();
    [ Edge("K"), Edge("2 -> 1") ]


    avocado> v1.addInEdge(v2, "D", "knows", { data : 1 });
    Edge("D")
    
    avocado> v1.getInEdges();
    [ Edge("K"), Edge("2 -> 1"), Edges("D") ]
 


 <hr>



<a name="1JSModuleGraphVertexAddOutEdge"></a>
<b><em>vertex</em>.addOutEdge(<em>peer</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> and returns the edge object.

<b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> with given <em>label</em> and returns the edge object.

<b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>, <em>data</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> with given <em>label</em> and properties defined in <em>data</em>. Returns the edge object.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")
    
    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8843127")
    
    avocado> v1.addOutEdge(v2);
    Edge(<graph>, "3999653:8974199")
    
    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]


    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")
    
    avocado> v1.addOutEdge(v2, null, "knows");
    Edge(<graph>, "3999653:8974199")
    
    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]


    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")
    
    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8777591")
    
    avocado> v1.addOutEdge(v2, null, "knows", { data : 1 });
    Edge(<graph>, "3999653:8974199")
    
    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]
 


 <hr>



<a name="1JSModuleGraphVertexEdges"></a>
<b><em>vertex</em>.edges()</b>

Returns a list of in- or outbound edges of the <em>vertex</em>.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    
    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:2310672")
    
    avocado> v2 = g.addVertex(); 
    Vertex(<graph>, "153246:2310673")
    
    avocado> e = g.addEdge(v1, v2);
    Edge(<graph>, "3999653:7197720")
    
    avocado> v1.edges();
    [  Edge(<graph>, "3999653:7197720") ]
    
    avocado> v2.edges();
    [  Edge(<graph>, "3999653:7197720") ]
 


 <hr>



<a name="1JSModuleGraphVertexGetId"></a>
<b><em>vertex</em>.getId()</b>

Returns the identifier of the <em>vertex</em>. If the vertex was deleted, then <tt>undefined</tt> is returned.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v = g.addVertex(null, { name : "Hugo" });
    Vertex(<graph>, "153246:2310672")
    
    avocado> v.getId();
    "153246:2310672"
 


 <hr>



<a name="1JSModuleGraphVertexGetInEdges"></a>
<b><em>vertex</em>.getInEdges(<em>label</em>, ...)</b>

Returns a list of inbound edges of the <em>vertex</em> with given label(s).

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graphs", "vertices", "edges");
    
    avocado> v1 = g.addVertex(null, { name : "Hugo" });
    Vertex(<graph>, "153246:2310672")
    
    avocado> v2 = g.addVertex(null, { name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")
    
    avocado> e1 = g.addEdge(v1, v2, null, "knows");
    Edge(<graph>, "3999653:7360858")
    
    avocado> e2 = g.addEdge(v1, v2, null, "hates");
    Edge(<graph>, "3999653:7426394")
    
    avocado> v2.getInEdges();
    [ Edge(<graph>, "3999653:7360858"), Edge(<graph>, "3999653:7426394") ]
    
    avocado> v2.getInEdges("knows");
    [ Edge(<graph>, "3999653:7360858") ]
    
    avocado> v2.getInEdges("hates");
    [ Edge(<graph>, "3999653:7426394") ]
    
    avocado> v2.getInEdges("knows", "hates");
    [ Edge(<graph>, "3999653:7360858"), Edge(<graph>, "3999653:7426394") ]
 


 <hr>



<a name="1JSModuleGraphVertexGetOutEdges"></a>
<b><em>vertex</em>.getOutEdges(<em>label</em>, ...)</b>

Returns a list of outbound edges of the <em>vertex</em> with given label(s).

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    
    avocado> v1 = g.addVertex(null, { name : "Hugo" });
    Vertex(<graph>, "153246:2310672")
    
    avocado> v2 = g.addVertex(null, { name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")
    
    avocado> e1 = g.addEdge(v1, v2, null, "knows");
    Edge(<graph>, "3999653:7360858")
    
    avocado> e2 = g.addEdge(v1, v2, null, "hates");
    Edge(<graph>, "3999653:7426394")
    
    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:7360858"), Edge(<graph>, "3999653:7426394") ]
    
    avocado> v1.getOutEdges("knows");
    [ Edge(<graph>, "3999653:7360858") ]
    
    avocado> v1.getOutEdges("hates");
    [ Edge(<graph>, "3999653:7426394") ]
    
    avocado> v1.getOutEdges("knows", "hates");
    [ Edge(<graph>, "3999653:7360858"), Edge(<graph>, "3999653:7426394") ]
 


 <hr>



<a name="1JSModuleGraphVertexGetProperty"></a>
<b><em>vertex</em>.getProperty(<em>name</em>)</b>

Returns the property <em>name</em> a <em>vertex</em>.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v = g.addVertex(null, { name : "Hugo" });
    Vertex(<graph>, "153246:2310672")
    
    avocado> v.getProperty("name");
    Hugo
 


 <hr>



<a name="1JSModuleGraphVertexGetPropertyKeys"></a>
<b><em>vertex</em>.getPropertyKeys()</b>

Returns all propety names a <em>vertex</em>.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v = g.addVertex(null, { name : "Hugo" });
    Vertex(<graph>, "153246:2310672")
    
    avocado> v.getPropertyKeys();
    [ "name" ]
    
    avocado> v.setProperty("email", "hugo@hugo.de");
    "hugo@hugo.de"
    
    avocado> v.getPropertyKeys();
    [ "name", "email" ]
 


 <hr>



<a name="1JSModuleGraphVertexProperties"></a>
<b><em>vertex</em>.properties()</b>

Returns all properties and their values of a <em>vertex</em>

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v = g.addVertex(null, { name : "Hugo" });
    Vertex(<graph>, "153246:2310672")
    
    avocado> v.properties();
    { name : "Hugo" }
 


 <hr>



<a name="1JSModuleGraphVertexSetProperty"></a>
<b><em>vertex</em>.setProperty(<em>name</em>, <em>value</em>)</b>

Changes or sets the property <em>name</em> a <em>vertex</em> to <em>value</em>.

<b>Examples</b>



    avocado> var Graph = require("graph").Graph;
    
    avocado> g = new Graph("graph", "vertices", "edges");
    Graph("vertices", "edges")
    
    avocado> v = g.addVertex(null, { name : "Hugo" });
    Vertex(<graph>, "153246:2310672")
    
    avocado> v.getProperty("name");
    "Hugo"
    
    avocado> v.setProperty("name", "Emil");
    "Emil"
    
    avocado> v.getProperty("name");
    "Emil"
 




<a name="1JSModuleGraphEdge"></a>

## Edge Methods

<a name="1JSModuleGraphEdgeGetId"></a>
<b><em>edge</em>.getId()</b>

Returns the identifier of the <em>edge</em>.

<b>Examples</b>



    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:2310672")
    
    avocado> e = g.addEdge(v, v, 1, "self");
    Edge(1)
    
    avocado> e.getId();
    1
 


 <hr>



<a name="1JSModuleGraphEdgeGetInVertex"></a>
<b><em>edge</em>.getInVertex()</b>

Returns the vertex at the head of the <em>edge</em>.

<b>Examples</b>



    avocado> v1 = g.addVertex(1);
    Vertex(1)
    
    avocado> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    avocado> e.getInVertex();
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphEdgeGetLabel"></a>
<b><em>edge</em>.getLabel()</b>

Returns the label of the <em>edge</em>.

<b>Examples</b>



    avocado> v = g.addVertex(1);
    Vertex(1)
    
    avocado> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    avocado> e.getLabel();
    knows
 


 <hr>



<a name="1JSModuleGraphEdgeGetOutVertex"></a>
<b><em>edge</em>.getOutVertex()</b>

Returns the vertex at the tail of the <em>edge</em>.

<b>Examples</b>



    avocado> v = g.addVertex(1);
    Vertex(1)
    
    avocado> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    avocado> e.getOutVertex();
    Vertex(1)
 


 <hr>



<a name="1JSModuleGraphEdgeGetProperty"></a>
<b><em>edge</em>.getProperty(<em>name</em>)</b>

Returns the property <em>name</em> an <em>edge</em>.

<b>Examples</b>



    avocado> v = g.addVertex(1);
    Vertex(1)
    
    avocado> e = g.addEdge(v, v, 2, "self", { "weight" : 10 });
    Edge(2)
    
    avocado> e.getProperty("weight");
    10
 


 <hr>



<a name="1JSModuleGraphEdgeGetPropertyKeys"></a>
<b><em>edge</em>.getPropertyKeys()</b>

Returns all propety names an <em>edge</em>.

<b>Examples</b>



    avocado> v = g.addVertex(1);
    Vertex(1)
    
    avocado> e = g.addEdge(v, v, 2, "self", { weight: 10 })
    Edge(2)
    
    avocado> e.getPropertyKeys()
    [ "weight" ]
    
    avocado> e.setProperty("name", "Hugo");
    Hugo
    
    avocado> e.getPropertyKeys()
    [ "weight", "name" ]
 


 <hr>



<a name="1JSModuleGraphEdgeProperties"></a>
<b><em>edge</em>.properties()</b>

Returns all properties and their values of an <em>edge</em>

<b>Examples</b>



    avocado> v = g.addVertex(1);
    Vertex(1)
    
    avocado> e = g.addEdge(2, v, v, "knows");
    Edge(2)
    
    avocado> e.properties();
    { "weight" : 10 }
 


 <hr>



<a name="1JSModuleGraphEdgeSetProperty"></a>
<b><em>edge</em>.setProperty(<em>name</em>, <em>value</em>)</b>

Changes or sets the property <em>name</em> an <em>edges</em> to <em>value</em>.

<b>Examples</b>



    avocado> v = g.addVertex(1);
    Vertex(1)
    
    avocado> e = g.addEdge(v, v, 2, "self", { weight: 10 })
    Edge(2)
    
    avocado> e.getPropert("weight")
    10
    
    avocado> e.setProperty("weight", 20);
    20
    
    avocado> e.getPropert("weight")
    20
 


 


