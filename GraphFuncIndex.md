# Index of Graph Functions

<ol><li>
Graph
<ol><li>
Graph constructor
</li><li>
Graph.addEdge
</li><li>
Graph.addVertex
</li></ol>
</li><li>
Vertex
<ol><li>
Vertex.getId
</li><li>
Vertex.getInEdges
</li><li>
Vertex.getOutEdges
</li><li>
Vertex.getProperty
</li><li>
Vertex.getPropertyKeys
</li><li>
Vertex.setProperty
</li><li>
Vertex.edges
</li><li>
Vertex.properties
</li></ol>
</li><li>
Edge
<ol><li>
Edge.getId
</li><li>
Edge.getInVertex
</li><li>
Edge.getLabel
</li><li>
Edge.getOutVertex
</li><li>
Edge.getProperty
</li><li>
Edge.getPropertyKeys
</li><li>
Edge.setProperty
</li></ol>
</li></ol>





## Graph

<tt><b>Graph(<em>vertices</em>, <em>edges</em>)</b></tt>

Constructs a new graph object using the collection <em>vertices</em> for
all vertices and the collection <em>edges</em> for all edges.

    avocado> var g = new Graph(db.vertices, edges.edges);
    avocado> g;
    Graph("vertices", "edges")

    avocado> new Graph("vertices", "edges");
    Graph("vertices", "edges")

<tt><b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>,
<em>label</em>)</b></tt>

Creates a new edge from <em>out</em> to <em>in</em> with <em>label</em>
and returns the edge object.

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" });
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows");
    Edge(<graph>, "3999653:5570857")

<tt><b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>label</em>,
<em>data</em>)</b></tt>

Creates a new edge and returns the edge object. The edge contains the
properties defined in <em>data</em>.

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

<tt><b><em>graph</em>.addVertex()</b></tt>

Creates a new vertex and returns the vertex object.

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:1824463")

<tt><b><em>graph</em>.addVertex(<em>data</em>)</b></tt>

Creates a new vertex and returns the vertex object. The vertex contains
the properties defined in <em>data</em>.

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2034680")

    avocado> v.getProperty("name");
    "Hugo"

## Vertex

<tt><b><em>vertex</em>.getId()</b></tt>

Returns the identifier of the <em>vertex</em>.

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.getId();
    "153246:2310672"

<tt><b><em>vertex</em>.getInEdges(<em>label</em>, ...)</b></tt>

Returns a list of inbound edges of the <em>vertex</em> with given
label(s).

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

<tt><b><em>vertex</em>.getOutEdges(<em>label</em>, ...)</b></tt>

Returns a list of outbound edges of the <em>vertex</em> with given
label(s).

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

<tt><b><em>vertex</em>.getProperty(<em>name</em>)</b></tt>

Returns the property <em>name</em> a <em>vertex</em>.

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.getProperty("name");
    "Hugo"

<tt><b><em>vertex</em>.getPropertyKeys()</b></tt>

Returns all propety names a <em>vertex</em>.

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

<tt><b><em>vertex</em>.setProperty(<em>name</em>,
<em>value</em>)</b></tt>

Changes or sets the property <em>name</em> a <em>vertex</em> to
<em>value</em>.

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

<tt><b><em>vertex</em>.edges()</b></tt>

Returns a list of in- or outbound edges of the <em>vertex</em>.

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

<tt><b><em>vertex</em>.properties()</b></tt>

Returns all properties and their values of a <em>vertex</em>

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v.properties();
    { name : "Hugo" }

## Edge

<tt><b><em>edge</em>.getId()</b></tt>

Returns the identifier of the <em>edge</em>.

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

<tt><b><em>edge</em>.getInVertex()</b></tt>

Returns the vertex at the head of the <em>edge</em>.

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e1 = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7360858")

    avocado> e1.getInVertex();
    Vertex(<graph>, "153246:2310673")

<tt><b><em>edge</em>.getLabel()</b></tt>

Returns the label of the <em>edge</em>.

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e1 = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7360858")

    avocado> e1.getLabel();
    "knows"

<tt><b><em>edge</em>.getOutVertex()</b></tt>

Returns the vertex at the tail of the <em>edge</em>.

    avocado> g = new Graph("vertices", "edges");

    avocado> v1 = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2310672")

    avocado> v2 = g.addVertex({ name : "Emil" }); 
    Vertex(<graph>, "153246:2310673")

    avocado> e = g.addEdge(v1, v2, "knows", { "weight" : 10 });
    Edge(<graph>, "3999653:7360858")

    avocado> e.getOutVertex();
    Vertex(<graph>, "153246:2310672")

<tt><b><em>edge</em>.getProperty(<em>name</em>)</b></tt>

Returns the property <em>name</em> an <em>edge</em>.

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

<tt><b><em>vertex</em>.getPropertyKeys()</b></tt>

Returns all propety names a <em>vertex</em>.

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

<tt><b><em>edge</em>.setProperty(<em>name</em>, <em>value</em>)</b></tt>

Changes or sets the property <em>name</em> an <em>edges</em> to
<em>value</em>.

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
