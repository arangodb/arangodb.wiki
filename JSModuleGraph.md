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
 XMLMISSING Graph( XMLMISSING name XMLMISSING ,  XMLMISSING vertices XMLMISSING ,  XMLMISSING edges XMLMISSING ) XMLMISSING 

Constructs a new graph object using the collection  XMLMISSING vertices XMLMISSING  for all vertices and the collection  XMLMISSING edges XMLMISSING  for all edges. Note that it is possible to construct two graphs with the same vertex set, but different edge sets.

 XMLMISSING Graph( XMLMISSING name XMLMISSING ) XMLMISSING 

Returns a known graph.



    arango> var Graph = require("graph").Graph;
    
    arango> new Graph("graph", db.vertices, db.edges);
    Graph("graph")
    
    arango> new Graph("graph", "vertices", "edges");
    Graph("graph")
 

 <hr>



<a name="1JSModuleGraphGraphAddEdge"></a>
 XMLMISSING  XMLMISSING graph XMLMISSING .addEdge( XMLMISSING out XMLMISSING ,  XMLMISSING in XMLMISSING ,  XMLMISSING id XMLMISSING ) XMLMISSING 

Creates a new edge from  XMLMISSING out XMLMISSING  to  XMLMISSING in XMLMISSING  and returns the edge object. The identifier  XMLMISSING id XMLMISSING  must be a unique identifier or null.

 XMLMISSING  XMLMISSING graph XMLMISSING .addEdge( XMLMISSING out XMLMISSING ,  XMLMISSING in XMLMISSING ,  XMLMISSING id XMLMISSING ,  XMLMISSING label XMLMISSING ) XMLMISSING 

Creates a new edge from  XMLMISSING out XMLMISSING  to  XMLMISSING in XMLMISSING  with  XMLMISSING label XMLMISSING  and returns the edge object.

 XMLMISSING  XMLMISSING graph XMLMISSING .addEdge( XMLMISSING out XMLMISSING ,  XMLMISSING in XMLMISSING ,  XMLMISSING id XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

Creates a new edge and returns the edge object. The edge contains the properties defined in  XMLMISSING data XMLMISSING .

 XMLMISSING  XMLMISSING graph XMLMISSING .addEdge( XMLMISSING out XMLMISSING ,  XMLMISSING in XMLMISSING ,  XMLMISSING id XMLMISSING ,  XMLMISSING label XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

Creates a new edge and returns the edge object. The edge has the label  XMLMISSING label XMLMISSING  and contains the properties defined in  XMLMISSING data XMLMISSING .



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
 XMLMISSING  XMLMISSING graph XMLMISSING .addVertex( XMLMISSING id XMLMISSING ) XMLMISSING 

Creates a new vertex and returns the vertex object. The identifier  XMLMISSING id XMLMISSING  must be a unique identifier or null.

 XMLMISSING  XMLMISSING graph XMLMISSING .addVertex( XMLMISSING id XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

Creates a new vertex and returns the vertex object. The vertex contains the properties defined in  XMLMISSING data XMLMISSING .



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
 XMLMISSING  XMLMISSING graph XMLMISSING .getEdges() XMLMISSING 

Returns an iterator for all edges of the graph. The iterator supports the methods  XMLMISSING hasNext XMLMISSING  and  XMLMISSING next XMLMISSING .



    arango> f = g.getEdges();
    [edge iterator]
    
    arango> f.hasNext();
    true
    
    arango> e = f.next();
    Edge(<graph>, "2141724:4636053")
 

 <hr>



<a name="1JSModuleGraphGraphGetVertex"></a>
 XMLMISSING  XMLMISSING graph XMLMISSING .getVertex( XMLMISSING id XMLMISSING ) XMLMISSING 

Returns the vertex identified by  XMLMISSING id XMLMISSING  or <tt>null</tt>.



    arango> g.addVertex(1);
    Vertex(1)
    
    arango> g.getVertex(1)
    Vertex(1)
 

 <hr>



<a name="1JSModuleGraphGraphGetVertices"></a>
 XMLMISSING  XMLMISSING graph XMLMISSING .getVertices() XMLMISSING 

Returns an iterator for all vertices of the graph. The iterator supports the methods  XMLMISSING hasNext XMLMISSING  and  XMLMISSING next XMLMISSING .



    arango> f = g.getVertices();
    [vertex iterator]
    
    arango> f.hasNext();
    true
    
    arango> v = f.next();
    Vertex(18364)
 

 <hr>



<a name="1JSModuleGraphGraphRemoveVertex"></a>
 XMLMISSING  XMLMISSING graph XMLMISSING .removeVertex( XMLMISSING vertex XMLMISSING ) XMLMISSING 

Deletes the  XMLMISSING vertex XMLMISSING  and all its edges.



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
 XMLMISSING  XMLMISSING graph XMLMISSING .removeEdge( XMLMISSING vertex XMLMISSING ) XMLMISSING 

Deletes the  XMLMISSING edge XMLMISSING . Note that the in and out vertices are left untouched.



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
 XMLMISSING  XMLMISSING graph XMLMISSING .drop() XMLMISSING 

Drops the graph, the vertices, and the edges. Handle with care. 



<a name="1JSModuleGraphVertex"></a>

## Vertex Methods

<a name="1JSModuleGraphVertexAddInEdge"></a>
 XMLMISSING  XMLMISSING vertex XMLMISSING .addInEdge( XMLMISSING peer XMLMISSING ,  XMLMISSING id XMLMISSING ) XMLMISSING 

Creates a new edge from  XMLMISSING peer XMLMISSING  to  XMLMISSING vertex XMLMISSING  and returns the edge object. The identifier  XMLMISSING id XMLMISSING  must be a unique identifier or null.

 XMLMISSING  XMLMISSING vertex XMLMISSING .addInEdge( XMLMISSING peer XMLMISSING ,  XMLMISSING id XMLMISSING ,  XMLMISSING label XMLMISSING ) XMLMISSING 

Creates a new edge from  XMLMISSING peer XMLMISSING  to  XMLMISSING vertex XMLMISSING  with given label and returns the edge object.

 XMLMISSING  XMLMISSING vertex XMLMISSING .addInEdge( XMLMISSING peer XMLMISSING ,  XMLMISSING id XMLMISSING ,  XMLMISSING label XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

Creates a new edge from  XMLMISSING peer XMLMISSING  to  XMLMISSING vertex XMLMISSING  with given label and properties defined in  XMLMISSING data XMLMISSING . Returns the edge object.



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
 XMLMISSING  XMLMISSING vertex XMLMISSING .addOutEdge( XMLMISSING peer XMLMISSING ) XMLMISSING 

Creates a new edge from  XMLMISSING vertex XMLMISSING  to  XMLMISSING peer XMLMISSING  and returns the edge object.

 XMLMISSING  XMLMISSING vertex XMLMISSING .addOutEdge( XMLMISSING peer XMLMISSING ,  XMLMISSING label XMLMISSING ) XMLMISSING 

Creates a new edge from  XMLMISSING vertex XMLMISSING  to  XMLMISSING peer XMLMISSING  with given  XMLMISSING label XMLMISSING  and returns the edge object.

 XMLMISSING  XMLMISSING vertex XMLMISSING .addOutEdge( XMLMISSING peer XMLMISSING ,  XMLMISSING label XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

Creates a new edge from  XMLMISSING vertex XMLMISSING  to  XMLMISSING peer XMLMISSING  with given  XMLMISSING label XMLMISSING  and properties defined in  XMLMISSING data XMLMISSING . Returns the edge object.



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
 XMLMISSING  XMLMISSING vertex XMLMISSING .edges() XMLMISSING 

Returns a list of in- or outbound edges of the  XMLMISSING vertex XMLMISSING .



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
 XMLMISSING  XMLMISSING vertex XMLMISSING .getId() XMLMISSING 

Returns the identifier of the  XMLMISSING vertex XMLMISSING . If the vertex was deleted, then <tt>undefined</tt> is returned.



    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getId();
    "1"
 

 <hr>



<a name="1JSModuleGraphVertexGetInEdges"></a>
 XMLMISSING  XMLMISSING vertex XMLMISSING .getInEdges( XMLMISSING label XMLMISSING , ...) XMLMISSING 

Returns a list of inbound edges of the  XMLMISSING vertex XMLMISSING  with given label(s).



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
 XMLMISSING  XMLMISSING vertex XMLMISSING .getOutEdges( XMLMISSING label XMLMISSING , ...) XMLMISSING 

Returns a list of outbound edges of the  XMLMISSING vertex XMLMISSING  with given label(s).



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
 XMLMISSING  XMLMISSING vertex XMLMISSING .getProperty( XMLMISSING name XMLMISSING ) XMLMISSING 

Returns the property  XMLMISSING name XMLMISSING  a  XMLMISSING vertex XMLMISSING .



    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.getProperty("name");
    Hugo
 

 <hr>



<a name="1JSModuleGraphVertexGetPropertyKeys"></a>
 XMLMISSING  XMLMISSING vertex XMLMISSING .getPropertyKeys() XMLMISSING 

Returns all propety names a  XMLMISSING vertex XMLMISSING .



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
 XMLMISSING  XMLMISSING vertex XMLMISSING .properties() XMLMISSING 

Returns all properties and their values of a  XMLMISSING vertex XMLMISSING 



    arango> v = g.addVertex(1, { name : "Hugo" });
    Vertex(1)
    
    arango> v.properties();
    { name : "Hugo" }
 

 <hr>



<a name="1JSModuleGraphVertexSetProperty"></a>
 XMLMISSING  XMLMISSING vertex XMLMISSING .setProperty( XMLMISSING name XMLMISSING ,  XMLMISSING value XMLMISSING ) XMLMISSING 

Changes or sets the property  XMLMISSING name XMLMISSING  a  XMLMISSING vertex XMLMISSING  to  XMLMISSING value XMLMISSING .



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
 XMLMISSING  XMLMISSING edge XMLMISSING .getId() XMLMISSING 

Returns the identifier of the  XMLMISSING edge XMLMISSING .



    arango> v = g.addVertex("v");
    Vertex("v")
    
    arango> e = g.addEdge(v, v, 1, "self");
    Edge(1)
    
    arango> e.getId();
    1
 

 <hr>



<a name="1JSModuleGraphEdgeGetInVertex"></a>
 XMLMISSING  XMLMISSING edge XMLMISSING .getInVertex() XMLMISSING 

Returns the vertex at the head of the  XMLMISSING edge XMLMISSING .



    arango> v1 = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango> e.getInVertex();
    Vertex(1)
 

 <hr>



<a name="1JSModuleGraphEdgeGetLabel"></a>
 XMLMISSING  XMLMISSING edge XMLMISSING .getLabel() XMLMISSING 

Returns the label of the  XMLMISSING edge XMLMISSING .



    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango> e.getLabel();
    knows
 

 <hr>



<a name="1JSModuleGraphEdgeGetOutVertex"></a>
 XMLMISSING  XMLMISSING edge XMLMISSING .getOutVertex() XMLMISSING 

Returns the vertex at the tail of the  XMLMISSING edge XMLMISSING .



    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self");
    Edge(2)
    
    arango> e.getOutVertex();
    Vertex(1)
 

 <hr>



<a name="1JSModuleGraphEdgeGetProperty"></a>
 XMLMISSING  XMLMISSING edge XMLMISSING .getProperty( XMLMISSING name XMLMISSING ) XMLMISSING 

Returns the property  XMLMISSING name XMLMISSING  an  XMLMISSING edge XMLMISSING .



    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "self", { "weight" : 10 });
    Edge(2)
    
    arango> e.getProperty("weight");
    10
 

 <hr>



<a name="1JSModuleGraphEdgeGetPropertyKeys"></a>
 XMLMISSING  XMLMISSING edge XMLMISSING .getPropertyKeys() XMLMISSING 

Returns all propety names an  XMLMISSING edge XMLMISSING .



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
 XMLMISSING  XMLMISSING edge XMLMISSING .properties() XMLMISSING 

Returns all properties and their values of an  XMLMISSING edge XMLMISSING 



    arango> v = g.addVertex(1);
    Vertex(1)
    
    arango> e = g.addEdge(v, v, 2, "knows");
    Edge(2)
    
    arango> e.properties();
    { "weight" : 10 }
 

 <hr>



<a name="1JSModuleGraphEdgeSetProperty"></a>
 XMLMISSING  XMLMISSING edge XMLMISSING .setProperty( XMLMISSING name XMLMISSING ,  XMLMISSING value XMLMISSING ) XMLMISSING 

Changes or sets the property  XMLMISSING name XMLMISSING  an  XMLMISSING edges XMLMISSING  to  XMLMISSING value XMLMISSING .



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
 

 


