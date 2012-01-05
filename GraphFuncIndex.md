# Index of Graph Functions

<ol><li>
Graph
<ol><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexGraphConstructor">Graph
constructor</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexGraphAddEdge">Graph.addEdge</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexGraphAddVertex">Graph.addVertex</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexGraphGetVertex">Graph.getVertex</a>
</li></ol>
</li><li>
Vertex
<ol><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexEdges">Vertex.edges</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexAddInEdge">Vertex.addInEdge</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexAddOutEdge">Vertex.addOutEdge</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexGetId">Vertex.getId</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexGetInEdges">Vertex.getInEdges</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexGetOutEdges">Vertex.getOutEdges</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexGetProperty">Vertex.getProperty</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexGetPropertyKeys">Vertex.getPropertyKeys</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexProperties">Vertex.properties</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexVertexSetProperty">Vertex.setProperty</a>
</li></ol>
</li><li>
Edge
<ol><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexEdgeGetId">Edge.getId</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexEdgeGetInVertex">Edge.getInVertex</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexEdgeGetLabel">Edge.getLabel</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexEdgeGetOutVertex">Edge.getOutVertex</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexEdgeGetProperty">Edge.getProperty</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexEdgeGetPropertyKeys">Edge.getPropertyKeys</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexEdgeProperties">Edge.properties</a>
</li><li>
<a href="GraphFuncIndex#wiki-1GraphFuncIndexEdgeSetProperty">Edge.setProperty</a>
</li></ol>
</li></ol>





<a name="1Graph"></a>
## Graph

<a name="1GraphFuncIndexGraphConstructor"></a>
<b>Graph(<em>vertices</em>, <em>edges</em>)</b>

Constructs a new graph object using the collection <em>vertices</em> for
all vertices and the collection <em>edges</em> for all edges.

    avocado> var Graph = require("graph").Graph;

    avocado> var g = new Graph(db.vertices, edges.edges);
    avocado> g;
    Graph("vertices", "edges")

    avocado> new Graph("vertices", "edges");
    Graph("vertices", "edges")

<a name="1GraphFuncIndexGraphAddEdge"></a>
<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>)</b>

Creates a new edge from <em>out</em> to <em>in</em> and returns the edge
object.

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>label</em>)</b>

Creates a new edge from <em>out</em> to <em>in</em> with <em>label</em>
and returns the edge object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" });
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows");
    Edge(<graph>, "3999653:5570857")

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>data</em>)</b>

Creates a new edge and returns the edge object. The edge contains the
properties defined in <em>data</em>.

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>label</em>,
<em>data</em>)</b>

Creates a new edge and returns the edge object. The edge has the label
<em>label</em> and contains the properties defined in <em>data</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" });
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:5570857")

    avocado> e.getProperty(e, "weight");
    10

<a name="1GraphFuncIndexGraphAddVertex"></a>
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

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2034680")

    avocado> v.getProperty("name");
    "Hugo"

<a name="1GraphFuncIndexGraphGetVertex"></a>
<b><em>graph</em>.getVertex(<em>id</em>)</b>

Returns the vertex identified by <em>id</em> or undefined.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:1824463")

<a name="1Vertex"></a>
## Vertex

<a name="1GraphFuncIndexVertexEdges"></a> <b><em>vertex</em>.edges()</b>

Returns a list of in- or outbound edges of the <em>vertex</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7197720")

    avocado> v1.edges();
    [  Edge(<graph>, "3999653:7197720") ]

    avocado> v2.edges();
    [  Edge(<graph>, "3999653:7197720") ]

<a name="1GraphFuncIndexVertexAddInEdge"></a>
<b><em>vertex</em>.addInEdge(<em>peer</em>, <em>label</em>)</b>

Creates a new edge from <em>peer</em> to <em>vertex</em> with given
label and returns the edge object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8777591")

    avocado> v3 = g.addVertex();
    Vertex(<graph>, "153246:8843127")

    avocado> v1.addInEdge(v2, "knows");
    Edge(<graph>, "3999653:8908663")

    avocado> v1.getInEdges();
    [ Edge(<graph>, "3999653:8908663") ]

    avocado> v1.addOutEdge(v3, "knows");
    Edge(<graph>, "3999653:8974199")

    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]

<b><em>vertex</em>.addInEdge(<em>peer</em>, <em>label</em>,
<em>data</em>)</b>

Creates a new edge from <em>peer</em> to <em>vertex</em> with given
label and properties defined in <em>data</em>. Returns the edge object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8777591")

    avocado> v3 = g.addVertex();
    Vertex(<graph>, "153246:8843127")

    avocado> v1.addInEdge(v2, "knows", { data : 1 });
    Edge(<graph>, "3999653:8908663")

    avocado> v1.getInEdges();
    [ Edge(<graph>, "3999653:8908663") ]

    avocado> v1.addOutEdge(v3, "knows", { data : 1 });
    Edge(<graph>, "3999653:8974199")

    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]

<a name="1GraphFuncIndexVertexAddOutEdge"></a>
<b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> with given
<em>label</em> and returns the edge object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8777591")

    avocado> v3 = g.addVertex();
    Vertex(<graph>, "153246:8843127")

    avocado> v1.addInEdge(v2, "knows");
    Edge(<graph>, "3999653:8908663")

    avocado> v1.getInEdges();
    [ Edge(<graph>, "3999653:8908663") ]

    avocado> v1.addOutEdge(v3, "knows");
    Edge(<graph>, "3999653:8974199")

    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]

<b><em>vertex</em>.addOutEdge(<em>peer</em>, <em>label</em>,
<em>data</em>)</b>

Creates a new edge from <em>vertex</em> to <em>peer</em> with given
<em>label</em> and properties defined in <em>data</em>. Returns the edge
object.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex();
    Vertex(<graph>, "153246:8712055")

    avocado> v2 = g.addVertex();
    Vertex(<graph>, "153246:8777591")

    avocado> v3 = g.addVertex();
    Vertex(<graph>, "153246:8843127")

    avocado> v1.addInEdge(v2, "knows", { data : 1 });
    Edge(<graph>, "3999653:8908663")

    avocado> v1.getInEdges();
    [ Edge(<graph>, "3999653:8908663") ]

    avocado> v1.addOutEdge(v3, "knows", { data : 1 });
    Edge(<graph>, "3999653:8974199")

    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:8974199") ]

<a name="1GraphFuncIndexVertexGetId"></a> <b><em>vertex</em>.getId()</b>

Returns the identifier of the <em>vertex</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.getId();
    "153246:2310672"

<a name="1GraphFuncIndexVertexGetInEdges"></a>
<b><em>vertex</em>.getInEdges(<em>label</em>, ...)</b>

Returns a list of inbound edges of the <em>vertex</em> with given
label(s).

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e1 = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7360858")

    avocado> e2 = g.addEdge(v1, v2, "hates", { "weight" : 10 });
    Edge(<graph>, "3999653:7426394")

    avocado> v2.getInEdges();
    [ Edge(<graph>, "3999653:7360858"), Edge(<graph>, "3999653:7426394") ]

    avocado> v2.getInEdges("knows");
    [ Edge(<graph>, "3999653:7360858") ]

    avocado> v2.getInEdges("hates");
    [ Edge(<graph>, "3999653:7426394") ]

<a name="1GraphFuncIndexVertexGetOutEdges"></a>
<b><em>vertex</em>.getOutEdges(<em>label</em>, ...)</b>

Returns a list of outbound edges of the <em>vertex</em> with given
label(s).

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e1 = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7360858")

    avocado> e2 = g.addEdge(v1, v2, "hates", { "weight" : 10 });
    Edge(<graph>, "3999653:7426394")

    avocado> v1.getOutEdges();
    [ Edge(<graph>, "3999653:7360858"), Edge(<graph>, "3999653:7426394") ]

    avocado> v1.getOutEdges(\'knows\');
    [ Edge(<graph>, "3999653:7360858") ]

    avocado> v1.getOutEdges(\'hates\');
    [ Edge(<graph>, "3999653:7426394") ]

<a name="1GraphFuncIndexVertexGetProperty"></a>
<b><em>vertex</em>.getProperty(<em>name</em>)</b>

Returns the property <em>name</em> a <em>vertex</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.getProperty("name");
    "Hugo"

<a name="1GraphFuncIndexVertexGetPropertyKeys"></a>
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

<a name="1GraphFuncIndexVertexProperties"></a>
<b><em>vertex</em>.properties()</b>

Returns all properties and their values of a <em>vertex</em>

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.properties();
    { name : "Hugo" }

<a name="1GraphFuncIndexVertexSetProperty"></a>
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

<a name="1Edge"></a>
## Edge

<a name="1GraphFuncIndexEdgeGetId"></a> <b><em>edge</em>.getId()</b>

Returns the identifier of the <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" });
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:5570857")

    avocado> e.getId();
    "3999653:5570857"

<a name="1GraphFuncIndexEdgeGetInVertex"></a>
<b><em>edge</em>.getInVertex()</b>

Returns the vertex at the head of the <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e1 = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7360858")

    avocado> e1.getInVertex();
    Vertex(<graph>, "153246:2310673")

<a name="1GraphFuncIndexEdgeGetLabel"></a>
<b><em>edge</em>.getLabel()</b>

Returns the label of the <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e1 = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7360858")

    avocado> e1.getLabel();
    "knows"

<a name="1GraphFuncIndexEdgeGetOutVertex"></a>
<b><em>edge</em>.getOutVertex()</b>

Returns the vertex at the tail of the <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7360858")

    avocado> e.getOutVertex();
    Vertex(<graph>, "153246:2310672")

<a name="1GraphFuncIndexEdgeGetProperty"></a>
<b><em>edge</em>.getProperty(<em>name</em>)</b>

Returns the property <em>name</em> an <em>edge</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" });
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:5570857")

    avocado> e.getProperty("weight");
    10

<a name="1GraphFuncIndexEdgeGetPropertyKeys"></a>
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

<a name="1GraphFuncIndexEdgeProperties"></a>
<b><em>edge</em>.properties()</b>

Returns all properties and their values of an <em>edge</em>

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" });
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:5570857")

    avocado> e.properties(e);
    { "weight" : 10 }

<a name="1GraphFuncIndexEdgeSetProperty"></a>
<b><em>edge</em>.setProperty(<em>name</em>, <em>value</em>)</b>

Changes or sets the property <em>name</em> an <em>edges</em> to
<em>value</em>.

    avocado> var Graph = require("graph").Graph;

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" });
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:5570857")

    avocado> e.getProperty("weight");
    10

    avocado> e.setProperty("weight", 20);
    20

    avocado> e.getProperty("weight");
    20
