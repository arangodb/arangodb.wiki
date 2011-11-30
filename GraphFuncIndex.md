# Index of Graph Functions

-   Graph constructor
-   Graph.addEdge
-   Graph.addVertex

## Graph

<b>Graph(<em>vertices</em>, <em>edges</em>)</b>

Constructs a new graph object using the collection <em>vertices</em> for
all vertices and the collection <em>edges</em> for all edges.

    avocado> var g = new Graph(db.vertices, edges.edges);
    avocado> g;
    Graph("vertices", "edges")

    avocado> new Graph("vertices", "edges");
    Graph("vertices", "edges")

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>label</em>)</b>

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

<b><em>graph</em>.addEdge(<em>out</em>, <em>in</em>, <em>label</em>,
<em>data</em>)</b>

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

    avocade> e.getProperty(e, "weight");
    10

<b><em>graph</em>.addVertex()</b>

Creates a new vertex and returns the vertex object.

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex();
    Vertex(<graph>, "153246:1824463")

<b><em>graph</em>.addVertex(<em>data</em>)</b>

Creates a new vertex and returns the vertex object. The vertex contains
the properties defined in <em>data</em>.

    avocado> g = new Graph("vertices", "edges");
    Graph("vertices", "edges")

    avocado> v = g.addVertex({ name : "Hugo" });
    Vertex(<graph>, "153246:2034680")

    avocado> v.getProperty("name");
    "Hugo"
