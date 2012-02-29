# Module "graph"

The graph module provides basic functions dealing with graph structures.
It exports the constructors for Graph, Vertex, and Edge.

<hr>

<ol><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraph">Graph Constructors and
Methods</a>
<ol><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraphAddEdge">Graph.addEdge</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraphAddVertex">Graph.addVertex</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraphConstructor">Graph
constructor</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertex">Graph.getEdges</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertex">Graph.getVertex</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraphGetVertices">Graph.getVertices</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraphRemoveEdge">Graph.removeEdge</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphGraphRemoveVertex">Graph.removeVertex</a>
</li></ol>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertex">Vertex Methods</a>
<ol><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexAddInEdge">Vertex.addInEdge</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexAddOutEdge">Vertex.addOutEdge</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexEdges">Vertex.edges</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetId">Vertex.getId</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetInEdges">Vertex.getInEdges</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetOutEdges">Vertex.getOutEdges</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetProperty">Vertex.getProperty</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexGetPropertyKeys">Vertex.getPropertyKeys</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexProperties">Vertex.properties</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphVertexSetProperty">Vertex.setProperty</a>
</li></ol>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdge">Edge Methods</a>
<ol><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetId">Edge.getId</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetInVertex">Edge.getInVertex</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetLabel">Edge.getLabel</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetOutVertex">Edge.getOutVertex</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetProperty">Edge.getProperty</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdgeGetPropertyKeys">Edge.getPropertyKeys</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdgeProperties">Edge.properties</a>
</li><li>
<a href="JSModuleGraph#wiki-1JSModuleGraphEdgeSetProperty">Edge.setProperty</a>
</li></ol>
</li></ol>



<hr>



<a name="1JSModuleGraphGraph"></a>
## Graph Constructors and Methods

<a name="1JSModuleGraphGraphConstructor"></a>
<b>Graph(<em>vertices</em>, <em>edges</em>)</b>

Constructs a new graph object using the collection <em>vertices</em> for
all vertices and the collection <em>edges</em> for all edges. Note that
it is possible to construct two graphs with the same vertex set, but
different edge sets.

    avocado> var Graph = require("graph").Graph;

    avocado> new Graph(db.vertices, edges.edges);
    Graph("vertices", "edges")

    avocado> new Graph("vertices", "edges");
    Graph("vertices", "edges")

<hr>



<a name="1JSModuleGraphGraphAddEdge"></a>
<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>)</b>

Creates a new edge from <em>out</em> to <em>in</em> and returns the edge
object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2);
    Edge(<graph>, "3999653:5570857")

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>label</em>)</b>

Creates a new edge from <em>out</em> to <em>in</em> with <em>label</em>
and returns the edge object.

    avocado> e = g.addEdge(v1, v2, "knows");
    Edge(<graph>, "3999653:5570857")

    avocado> e.getLabel();
    knows

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>data</em>)</b>

Creates a new edge and returns the edge object. The edge contains the
properties defined in <em>data</em>.

    avocado> e = g.addEdge(v1, v2, { name : "Emil");
    Edge(<graph>, "3999653:5570857")

    avocado> e.getProperty("name");
    Emil

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>label</em>,
<em>data</em>)</b>

Creates a new edge and returns the edge object. The edge has the label
<em>label</em> and contains the properties defined in <em>data</em>.

    avocado> e = g.addEdge(v1, v2, "knows", { weight : 10 });
    Edge(<graph>, "3999653:5570857")

    avocado> e.getLabel();
    knows

    avocado> e.getProperty(e, "weight");
    10

<hr>



<a name="1JSModuleGraphGraphAddVertex"></a>
<b><em>graph</em>.addVertex()</b>

Creates a new vertex and returns the vertex object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:1824463")

<b><em>graph</em>.addVertex(<em>data</em>)</b>

Creates a new vertex and returns the vertex object. The vertex contains
the properties defined in <em>data</em>.

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2034680")

    avocado> v.getProperty("name");
    Hugo

<hr>



<a name="1JSModuleGraphGraphGetEdges"></a>
<b><em>graph</em>.getEdges()</b>

Returns an iterator for all edges of the graph. The iterator supports
the methods <tt>hasNext</tt> and <tt>next</tt>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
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

Returns the vertex identified by <em>id</em> or undefined.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:1824463")

    avocado> g.getVertex("153246:1824463")
    Vertex(<graph>, "153246:1824463")

<hr>



<a name="1JSModuleGraphGraphGetVertices"></a>
<b><em>graph</em>.getVertices()</b>

Returns an iterator for all vertices of the graph. The iterator supports
the methods <tt>hasNext</tt> and <tt>next</tt>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> f = g.getVertices();
    [vertex iterator]

    avocado> f.hasNext();
    true

    avocado> v = f.next();
    Vertex(<graph>, "179962:1945116")

<hr>



<a name="1JSModuleGraphGraphRemoveVertex"></a>
<b><em>graph</em>.removeVertex(<em>vertex</em>)</b>

Deletes the <em>vertex</em> and all its edges.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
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

Deletes the <em>edge</em>. Note that the in and out vertices are left
untouched.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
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

<a name="1JSModuleGraphVertex"></a>
## Vertex Methods

<a name="1JSModuleGraphVertexAddInEdge"></a>
<b><em>vertex</em>.addInEdge(<em>peer</em>)</b>

Creates a new edge from <em>peer</em> to <em>vertex</em> and returns the
edge object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8777591")

    avocado> v1.addInEdge(v2);
    Edge(<graph>, "3999653:8908663")

    avocado> v1.getInEdges();
    [ Edge(<graph>, "3999653:8908663") ]

<b><em>vertex</em>.addInEdge(<em>peer</em>, <em>label</em>)</b>

Creates a new edge from <em>peer</em> to <em>vertex</em> with given
label and returns the edge object.

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v1.addInEdge(v2, "knows");
    Edge(<graph>, "3999653:8908663")

    avocado> v1.getInEdges();
    [ Edge(<graph>, "3999653:8908663") ]

<b><em>vertex</em>.addInEdge(<em>peer</em>, <em>label</em>,
<em>data</em>)</b>

Creates a new edge from <em>peer</em> to <em>vertex</em> with given
label and properties defined in <em>data</em>. Returns the edge object.

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8777591")

    avocado> v1.addInEdge(v2, "knows", { data : 1 });
    Edge(<graph>, "3999653:8908663")

    avocado> v1.getInEdges();
    [ Edge(<graph>, "3999653:8908663") ]

<hr>



<a name="1JSModuleGraphVertexAddOutEdge"></a>
<b><em>vertex</em>.addOutEdge(<em>peer</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> and returns the
edge object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8843127")

    avocado> v1.addOutEdge(v2);
    Edge(<graph>, "3999653:8974199")

    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]

<b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> with given
<em>label</em> and returns the edge object.

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v1.addOutEdge(v2, "knows");
    Edge(<graph>, "3999653:8974199")

    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]

<b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>,
<em>data</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> with given
<em>label</em> and properties defined in <em>data</em>. Returns the edge
object.

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8777591")

    avocado> v1.addOutEdge(v2, "knows", { data : 1 });
    Edge(<graph>, "3999653:8974199")

    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]

<hr>



<a name="1JSModuleGraphVertexEdges"></a> <b><em>vertex</em>.edges()</b>

Returns a list of in- or outbound edges of the <em>vertex</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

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



<a name="1JSModuleGraphVertexGetId"></a> <b><em>vertex</em>.getId()</b>

Returns the identifier of the <em>vertex</em>. If the vertex was
deleted, then <tt>undefined</tt> is returned.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.getId();
    "153246:2310672"

<hr>



<a name="1JSModuleGraphVertexGetInEdges"></a>
<b><em>vertex</em>.getInEdges(<em>label</em>, ...)</b>

Returns a list of inbound edges of the <em>vertex</em> with given
label(s).

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e1 = g.addEdge(v1, v2, "knows");
    Edge(<graph>, "3999653:7360858")

    avocado> e2 = g.addEdge(v1, v2, "hates");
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

Returns a list of outbound edges of the <em>vertex</em> with given
label(s).

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e1 = g.addEdge(v1, v2, "knows");
    Edge(<graph>, "3999653:7360858")

    avocado> e2 = g.addEdge(v1, v2, "hates");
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

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.getProperty("name");
    Hugo

<hr>



<a name="1JSModuleGraphVertexGetPropertyKeys"></a>
<b><em>vertex</em>.getPropertyKeys()</b>

Returns all propety names a <em>vertex</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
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

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.properties();
    { name : "Hugo" }

<hr>



<a name="1JSModuleGraphVertexSetProperty"></a>
<b><em>vertex</em>.setProperty(<em>name</em>, <em>value</em>)</b>

Changes or sets the property <em>name</em> a <em>vertex</em> to
<em>value</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.getProperty("name");
    "Hugo"

    avocado> v.setProperty("name", "Emil");
    "Emil"

    avocado> v.getProperty("name");
    "Emil"

<a name="1JSModuleGraphEdge"></a>
## Edge Methods

<a name="1JSModuleGraphEdgeGetId"></a> <b><em>edge</em>.getId()</b>

Returns the identifier of the <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> e = g.addEdge(v, v, "self");
    Edge(<graph>, "3999653:5570857")

    avocado> e.getId();
    "3999653:5570857"

<hr>



<a name="1JSModuleGraphEdgeGetInVertex"></a>
<b><em>edge</em>.getInVertex()</b>

Returns the vertex at the head of the <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> e1 = g.addEdge(v, v, "self");
    Edge(<graph>, "3999653:7360858")

    avocado> e1.getInVertex();
    Vertex(<graph>, "153246:2310673")

<hr>



<a name="1JSModuleGraphEdgeGetLabel"></a>
<b><em>edge</em>.getLabel()</b>

Returns the label of the <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> e1 = g.addEdge(v, v, "self");
    Edge(<graph>, "3999653:7360858")

    avocado> e1.getLabel();
    knows

<hr>



<a name="1JSModuleGraphEdgeGetOutVertex"></a>
<b><em>edge</em>.getOutVertex()</b>

Returns the vertex at the tail of the <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> e = g.addEdge(v, v, "self");
    Edge(<graph>, "3999653:7360858")

    avocado> e.getOutVertex();
    Vertex(<graph>, "153246:2310672")

<hr>



<a name="1JSModuleGraphEdgeGetProperty"></a>
<b><em>edge</em>.getProperty(<em>name</em>)</b>

Returns the property <em>name</em> an <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> e = g.addEdge(v, v, "self", { "weight" : 10 });
    Edge(<graph>, "3999653:5570857")

    avocado> e.getProperty("weight");
    10

<hr>



<a name="1JSModuleGraphEdgeGetPropertyKeys"></a>
<b><em>edge</em>.getPropertyKeys()</b>

Returns all propety names an <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> e = g.addEdge(v, v, "self", { weight: 10 })
    Edge(<graph>, "2141724:6339989")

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

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:5570857")

    avocado> e.properties(e);
    { "weight" : 10 }

<hr>



<a name="1JSModuleGraphEdgeSetProperty"></a>
<b><em>edge</em>.setProperty(<em>name</em>, <em>value</em>)</b>

Changes or sets the property <em>name</em> an <em>edges</em> to
<em>value</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:2310672")

    avocado> e = g.addEdge(v, v, "self", { weight: 10 })
    Edge(<graph>, "2141724:6339989")

    avocado> e.getPropert("weight")
    10

    avocado> e.setProperty("weight", 20);
    20

    avocado> e.getPropert("weight")
    20
