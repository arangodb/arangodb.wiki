# Module "graph"




<ul><li><a href="JSModuleGraph#wiki-1JSModuleGraphIntro">First Steps with Graphs </a></li>
<li><a href="JSModuleGraph#wiki-1JSModuleGraphGraph">Graph Constructors and Methods </a>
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
<li><a href="JSModuleGraph#wiki-1JSModuleGraphVertex">Vertex Methods </a>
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
<li><a href="JSModuleGraph#wiki-1JSModuleGraphEdge">Edge Methods </a>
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


 

<a name="1JSModuleGraphIntro"></a>

## First Steps with Graphs 

A Graph consists of vertices and edges. The vertex collection contains the documents forming the vertices. The edge collection contains the documents forming the edges. Together both collections form a graph. Assume that the vertex collection is called <tt>vertices</tt> and the edges collection <tt>edges</tt>, then you can build a graph using the  Graph   constructor.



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


  Graph(  name  ,  vertices  ,  edges  )  

Constructs a new graph object using the collection  vertices   for all vertices and the collection  edges   for all edges. Note that it is possible to construct two graphs with the same vertex set, but different edge sets.

  Graph(  name  )  

Returns a known graph.





    arango> var Graph = require("org/arangodb/graph").Graph;
    
    arango> new Graph("graph", db.vertices, db.edges);
    Graph("graph")
    
    arango> new Graph("graph", "vertices", "edges");
    Graph("graph")
 

<a name="1JSModuleGraphGraphAddEdge"></a>


    graph  .addEdge(  out  ,  in  ,  id  )  

Creates a new edge from  out   to  in   and returns the edge object. The identifier  id   must be a unique identifier or null.

    graph  .addEdge(  out  ,  in  ,  id  ,  label  )  

Creates a new edge from  out   to  in   with  label   and returns the edge object.

    graph  .addEdge(  out  ,  in  ,  id  ,  data  )  

Creates a new edge and returns the edge object. The edge contains the properties defined in  data  .

    graph  .addEdge(  out  ,  in  ,  id  ,  label  ,  data  )  

Creates a new edge and returns the edge object. The edge has the label  label   and contains the properties defined in  data  .





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> v2 = g.addVertex(2);
    Vertex(2)
    
    arango> e = g.addEdge(v1, v2, 3);
    Edge(3)




    arango> e = g.addEdge(v1, v2, 4, "1->2", { name : "Emil");
    Edge(4)
 

<a name="1JSModuleGraphGraphAddVertex"></a>


    graph  .addVertex(  id  )  

Creates a new vertex and returns the vertex object. The identifier   id   must be a unique identifier or null.

    graph  .addVertex(  id  ,  data  )  

Creates a new vertex and returns the vertex object. The vertex contains the properties defined in  data  .



Without any properties:



    arango> v = g.addVertex("hugo");
    Vertex("hugo")


With given properties:



    arango> v = g.addVertex("Emil", { age : 123 });
    Vertex("Emil")
    
    arango> v.getProperty("age");
    123
 

<a name="1JSModuleGraphGraphGetEdges"></a>


    graph  .getEdges()  

Returns an iterator for all edges of the graph. The iterator supports the methods  hasNext   and  next  .





    arango> f = g.getEdges();
    [edge iterator]
    
    arango> f.hasNext();
    true
    
    arango> e = f.next();
    Edge(<graph>, "2141724:4636053")
 

<a name="1JSModuleGraphGraphGetVertex"></a>


    graph  .getVertex(  id  )  

Returns the vertex identified by  id   or <tt>null</tt>.





    arango> g.addVertex(1);
    Vertex(1)
    
    arango> g.getVertex(1)
    Vertex(1)
 

<a name="1JSModuleGraphGraphGetVertices"></a>


    graph  .getVertices()  

Returns an iterator for all vertices of the graph. The iterator supports the methods  hasNext   and  next  .





    arango> f = g.getVertices();
    [vertex iterator]
    
    arango> f.hasNext();
    true
    
    arango> v = f.next();
    Vertex(18364)
 

<a name="1JSModuleGraphGraphRemoveVertex"></a>


    graph  .removeVertex(  vertex  )  

Deletes the  vertex   and all its edges.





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


    graph  .removeEdge(  vertex  )  

Deletes the  edge  . Note that the in and out vertices are left untouched.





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


    graph  .drop()  

Drops the graph, the vertices, and the edges. Handle with care. 

<a name="1JSModuleGraphVertex"></a>

## Vertex Methods 

<a name="1JSModuleGraphVertexAddInEdge"></a>


    vertex  .addInEdge(  peer  ,  id  )  

Creates a new edge from  peer   to  vertex   and returns the edge object. The identifier  id   must be a unique identifier or null.

    vertex  .addInEdge(  peer  ,  id  ,  label  )  

Creates a new edge from  peer   to  vertex   with given label and returns the edge object.

    vertex  .addInEdge(  peer  ,  id  ,  label  ,  data  )  

Creates a new edge from  peer   to  vertex   with given label and properties defined in  data  . Returns the edge object.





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


    vertex  .addOutEdge(  peer  )  

Creates a new edge from  vertex   to  peer   and returns the edge object.

    vertex  .addOutEdge(  peer  ,  label  )  

Creates a new edge from  vertex   to  peer   with given  label   and returns the edge object.

    vertex  .addOutEdge(  peer  ,  label  ,  data  )  

Creates a new edge from  vertex   to  peer   with given  label   and properties defined in  data  . Returns the edge object.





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


    vertex  .edges()  

Returns a list of in- or outbound edges of the  vertex  .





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


    vertex  .getId()  

Returns the identifier of the  vertex  . If the vertex was deleted, then <tt>undefined</tt> is returned.





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getId();
    "1"
 

<a name="1JSModuleGraphVertexGetInEdges"></a>


    vertex  .getInEdges(  label  , ...)  

Returns a list of inbound edges of the  vertex   with given label(s).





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


    vertex  .getOutEdges(  label  , ...)  

Returns a list of outbound edges of the  vertex   with given label(s).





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


    vertex  .getEdges(  label  , ...)  

Returns a list of in- or outbound edges of the  vertex   with given label(s). 

<a name="1JSModuleGraphVertexGetProperty"></a>


    vertex  .getProperty(  name  )  

Returns the property  name   a  vertex  .





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getProperty("name");
    Hugo
 

<a name="1JSModuleGraphVertexGetPropertyKeys"></a>


    vertex  .getPropertyKeys()  

Returns all propety names a  vertex  .





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getPropertyKeys();
    [ "name" ]
    
    arango> v.setProperty("email", "hugo@hugo.de");
    "hugo@hugo.de"
    
    arango> v.getPropertyKeys();
    [ "name", "email" ]
 

<a name="1JSModuleGraphVertexProperties"></a>


    vertex  .properties()  

Returns all properties and their values of a  vertex  





    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.properties();
    { name : "Hugo" }
 

<a name="1JSModuleGraphVertexSetProperty"></a>


    vertex  .setProperty(  name  ,  value  )  

Changes or sets the property  name   a  vertex   to  value  .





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


    edge  .getId()  

Returns the identifier of the  edge  .





    arango> v = g.addVertex("v");
    Vertex("v")
    
    arango> e = g.addEdge(v, v, 1, "self");
    Edge(1)
    
    arango> e.getId();
    1
 

<a name="1JSModuleGraphEdgeGetInVertex"></a>


    edge  .getInVertex()  

Returns the vertex at the head of the  edge  .





    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango> e.getInVertex();
    Vertex(1)
 

<a name="1JSModuleGraphEdgeGetLabel"></a>


    edge  .getLabel()  

Returns the label of the  edge  .





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango> e.getLabel();
    knows
 

<a name="1JSModuleGraphEdgeGetOutVertex"></a>


    edge  .getOutVertex()  

Returns the vertex at the tail of the  edge  .





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango> e.getOutVertex();
    Vertex(1)
 

<a name="1JSModuleGraphEdgeGetPeerVertex"></a>


    edge  .getPeerVertex(  vertex  )  

Returns the peer vertex of the  edge   and the  vertex  .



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


    edge  .getProperty(  name  )  

Returns the property  name   an  edge  .





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self", { "weight" : 10 });
    Edge(2)
    
    arango> e.getProperty("weight");
    10
 

<a name="1JSModuleGraphEdgeGetPropertyKeys"></a>


    edge  .getPropertyKeys()  

Returns all propety names an  edge  .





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


    edge  .properties()  

Returns all properties and their values of an  edge  





    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango> e.properties();
    { "weight" : 10 }
 

<a name="1JSModuleGraphEdgeSetProperty"></a>


    edge  .setProperty(  name  ,  value  )  

Changes or sets the property  name   an  edges   to  value  .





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
 


