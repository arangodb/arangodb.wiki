# HTTP Interface for Blueprints implementations

Blueprints is a property graph model interface with provided implementations. Databases that implement the Blueprints interfaces automatically support Blueprints-enabled applications. ([http://tinkerpop.com/](http://tinkerpop.com/))

<a name="graph"></a>
 XMLMISSING POST /_api/blueprints/graph XMLMISSING create graph XMLMISSING 

 XMLMISSING POST /_api/blueprints/graph XMLMISSING 

Creates a new graph.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>name</tt>: The identifier or name of the new graph.</li><li><tt>verticesName</tt>: The name of the vertices collection.</li><li><tt>edgesName</tt>: The name of the egge collection.</li></ul>


Returns an object with an attribute <tt>graph</tt> containing a list of all graph properties.



    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/graph
    {"name" : "graph1", "verticesName" : "v", "edgesName" : "e"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "graph": {
        "_id": "1849955/7686033",
        "_rev": 7686033,
        "_key": "7686033",
        "vertices": 5523345,
        "edges": 6309777,
        "name": "graph1",
        "verticesName": "v",
        "edgesName": "e"
      },
      "error": false,
      "code": 200
    }
 



<a name="graph"></a>
 XMLMISSING GET /_api/blueprints/graph XMLMISSING get graph properties XMLMISSING 

 XMLMISSING GET /_api/blueprints/graph/ XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Returns an object with an attribute <tt>graph</tt> containing a list of all graph properties. 

get graph by name

    > curl -X GET --dump - http://localhost:8529/_api/blueprints/graph/graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "graph": {
        "_id": "1849955/16992145",
        "_rev": 16992145,
        "_key": "16992145",
        "vertices": 15157137,
        "edges": 15943569,
        "name": "graph1",
        "verticesName": "v",
        "edgesName": "e"
      },
      "error": false,
      "code": 200
    }


get graph by document id

    > curl -X GET --dump - http://localhost:8529/_api/blueprints/graph/1849955/16992145
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "graph": {
        "_id": "1849955/16992145",
        "_rev": 16992145,
        "_key": "16992145",
        "vertices": 15157137,
        "edges": 15943569,
        "name": "graph1",
        "verticesName": "v",
        "edgesName": "e"
      },
      "error": false,
      "code": 200
    }
 



<a name="graph"></a>
 XMLMISSING DELETE /_api/blueprints/graph XMLMISSING delete graph XMLMISSING 

 XMLMISSING DELETE /_api/blueprints/graph/ XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Deletes graph, edges and vertices



    > curl -X DELETE --dump - http://localhost:8529/_api/blueprints/graph/graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "deleted": true,
      "error": false,
      "code": 200
    }
 



<a name="vertex"></a>
 XMLMISSING POST /_api/blueprints/vertex XMLMISSING create vertex XMLMISSING 

 XMLMISSING POST /_api/blueprints/vertex?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Creates a vertex in a graph.

The call expects a JSON hash array as body with the vertex properties:

<ul><li><tt>$id</tt>: The identifier or name of the vertex (optional).</li><li>further optional attributes.</li></ul>


Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.



    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/vertex?graph=graph1
    {"$id" : "v1", "optional1" : "val1", "optional2" : "val2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "vertex": {
        "_id": "21186449/24332177",
        "_rev": 24332177,
        "_key": "24332177",
        "$id": "v1",
        "optional1": "val1",
        "optional2": "val2"
      },
      "error": false,
      "code": 200
    }
 



<a name="vertex"></a>
 XMLMISSING GET /_api/blueprints/vertex XMLMISSING get vertex XMLMISSING 

 XMLMISSING GET /_api/blueprints/vertex/ XMLMISSING vertex-identifier XMLMISSING ?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.



get vertex properties by $id

    > curl -X GET --dump - http://localhost:8529/_api/blueprints/vertex/v1?graph=graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "vertex": {
        "_id": "28133265/31278993",
        "_rev": 31278993,
        "_key": "31278993",
        "$id": "v1",
        "optional1": "val1",
        "optional2": "val2"
      },
      "error": false,
      "code": 200
    }


get vertex properties by document id

    > curl -X GET --dump - http://localhost:8529/_api/blueprints/vertex/28133265/31278993?graph=graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "vertex": {
        "_id": "28133265/31278993",
        "_rev": 31278993,
        "_key": "31278993",
        "$id": "v1",
        "optional1": "val1",
        "optional2": "val2"
      },
      "error": false,
      "code": 200
    }
 



<a name="vertex"></a>
 XMLMISSING PUT /_api/blueprints/vertex XMLMISSING update vertex XMLMISSING 

 XMLMISSING PUT /_api/blueprints/vertex/ XMLMISSING vertex-identifier XMLMISSING ?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Replaces the vertex properties.

The call expects a JSON hash array as body with the new vertex properties:

<ul><li><tt>$id</tt>: The identifier or name of the vertex (not changeable).</li></ul>


<ul><li>further optional attributes.</li></ul>


Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.



    > curl --data @- -X PUT --dump - http://localhost:8529/_api/blueprints/vertex/v1?graph=graph1
    {"optional1" : "val2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "vertex": {
        "_id": "39572966/42653158",
        "_rev": 42849766,
        "_key": "42653158",
        "$id": "v1",
        "optional1": "val2"
      },
      "error": false,
      "code": 200
    }
 



<a name="vertex"></a>
 XMLMISSING DELETE /_api/blueprints/vertex XMLMISSING delete vertex XMLMISSING 

 XMLMISSING DELETE /_api/blueprints/vertex/ XMLMISSING vertex-identifier XMLMISSING ?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Deletes vertex and all in and out edges of the vertex



    > curl -X DELETE --dump - http://localhost:8529/_api/blueprints/vertex/46519782/49599974?graph=graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "deleted": true,
      "error": false,
      "code": 200
    }
 



<a name="vertices"></a>
 XMLMISSING POST /_api/blueprints/vertices XMLMISSING get vertices XMLMISSING 

 XMLMISSING POST /_api/blueprints/vertices?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Returns a a cursor.

The call expects a JSON hash array as body to filter the edges:

<ul><li><tt>vertex</tt>: the identifier or name of a vertex. This selects inbound and outbound neighbors of a vertex. If a vertex is given the edge direction can be filterd by <tt>direction</tt> and labels of edges can be filterd by <tt>labels</tt>.</li><li><tt>direction</tt>: Filter for inbound (value "in") or outbound (value "out") neighbors. Default value is "any".</li><li><tt>key</tt>: filter the result vertices by a key value pair</li><li><tt>value</tt>: the value of the <tt>key</tt></li><li><tt>labels</tt>: filter by an array of edge labels</li><li><tt>batchSize</tt>: the batch size of the returned cursor</li></ul>




Select all vertices

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/vertices?graph=graph1
    {"batchSize" : 100 }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "44402657/47744993",
          "_rev": 47744993,
          "_key": "47744993",
          "optional2": 2,
          "$id": "id2",
          "optional1": "val1"
        },
        {
          "_id": "44402657/47810529",
          "_rev": 47810529,
          "_key": "47810529",
          "optional2": 2,
          "$id": "id3",
          "optional1": "val1"
        },
        {
          "_id": "44402657/47548385",
          "_rev": 47548385,
          "_key": "47548385",
          "optional2": 1,
          "$id": "id1",
          "optional1": "val1"
        },
        {
          "_id": "44402657/48007137",
          "_rev": 48007137,
          "_key": "48007137",
          "$id": "id5",
          "optional2": "val2"
        },
        {
          "_id": "44402657/47876065",
          "_rev": 47876065,
          "_key": "47876065",
          "optional2": 3,
          "$id": "id4",
          "optional1": "val1"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }


Select of all neighbors of a vertex.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/vertices?graph=graph1
    {"batchSize" : 100, "vertex" : "id2" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "44402657/47548385",
          "_rev": 47548385,
          "_key": "47548385",
          "optional2": 1,
          "$id": "id1",
          "optional1": "val1"
        },
        {
          "_id": "44402657/47810529",
          "_rev": 47810529,
          "_key": "47810529",
          "optional2": 2,
          "$id": "id3",
          "optional1": "val1"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }
    


Select of all outbound neighbors of a vertex.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/vertices?graph=graph1
    {"batchSize" : 100, "vertex" : "id2", "direction" : "out" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "44402657/47810529",
          "_rev": 47810529,
          "_key": "47810529",
          "optional2": 2,
          "$id": "id3",
          "optional1": "val1"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }
    
 Select of all neighbors of a vertex by a edge label.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/vertices?graph=graph1
    {"batchSize" : 100, "vertex" : "id2", "labels" : ["l2"] }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "44402657/47810529",
          "_rev": 47810529,
          "_key": "47810529",
          "optional2": 2,
          "$id": "id3",
          "optional1": "val1"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }
    


Select of vertices by key value

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/vertices?graph=graph1
    {"batchSize" : 100, "key" : "optional2", "value" : 3 }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "44402657/47876065",
          "_rev": 47876065,
          "_key": "47876065",
          "optional2": 3,
          "$id": "id4",
          "optional1": "val1"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }
    
 



<a name="edge"></a>
 XMLMISSING POST /_api/blueprints/edge XMLMISSING create edge XMLMISSING 

 XMLMISSING POST /_api/blueprints/edge?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Creates an edge in a graph.

The call expects a JSON hash array as body with the edge properties:

<ul><li><tt>$id</tt>: The identifier or name of the edge.</li></ul>


<ul><li><tt>_from</tt>: The identifier or name of the from vertex.</li></ul>


<ul><li><tt>_to</tt>: The identifier or name of the to vertex.</li></ul>


<ul><li><tt>$label</tt>: A label for the edge (optional).</li></ul>


<ul><li>further optional attributes.</li></ul>


Returns an object with an attribute <tt>edge</tt> containing the list of all edge properties.



    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/edge?graph=graph1
    {"$id" : "edge1", "_from" : "vert2", "_to" : "vert1", "optional1" : "val1"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "edge": {
        "_id": "54842854/57595366",
        "_rev": 57595366,
        "_key": "57595366",
        "_bidirectional": false,
        "_from": "54056422/57267686",
        "_to": "54056422/57071078",
        "$label": null,
        "$id": "edge1",
        "optional1": "val1"
      },
      "error": false,
      "code": 200
    }
 



<a name="edge"></a>
 XMLMISSING GET /_api/blueprints/edge XMLMISSING get edge XMLMISSING 

 XMLMISSING GET /_api/blueprints/edge/ XMLMISSING edge-identifier XMLMISSING ?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Returns an object with an attribute <tt>edge</tt> containing a list of all edge properties.



    > curl -X GET --dump - http://localhost:8529/_api/blueprints/edge/edge1?graph=graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "edge": {
        "_id": "74569190/77321702",
        "_rev": 77321702,
        "_key": "77321702",
        "_bidirectional": false,
        "_from": "73782758/76994022",
        "_to": "73782758/76797414",
        "$label": null,
        "$id": "edge1",
        "optional1": "val1"
      },
      "error": false,
      "code": 200
    }
 



<a name="edge"></a>
 XMLMISSING PUT /_api/blueprints/edge XMLMISSING update edge XMLMISSING 

 XMLMISSING PUT /_api/blueprints/edge/ XMLMISSING edge-identifier XMLMISSING ?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Replaces the optional edge properties.

The call expects a JSON hash array as body with the new edge properties.

Returns an object with an attribute <tt>edge</tt> containing a list of all edge properties.



    > curl --data @- -X PUT --dump - http://localhost:8529/_api/blueprints/edge/edge1?graph=graph1
    {"optional2" : "val2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "edge": {
        "_id": "82564582/85317094",
        "_rev": 85906918,
        "_key": "85317094",
        "_bidirectional": false,
        "_from": "81778150/84989414",
        "_to": "81778150/84792806",
        "$label": null,
        "$id": "edge1",
        "optional2": "val2"
      },
      "error": false,
      "code": 200
    }
 



<a name="edge"></a>
 XMLMISSING DELETE /_api/blueprints/edge XMLMISSING delete edge XMLMISSING 

 XMLMISSING DELETE /_api/blueprints/edge/ XMLMISSING edge-identifier XMLMISSING ?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Deletes an edges of the graph



    > curl -X DELETE --dump - http://localhost:8529/_api/blueprints/edge/edge1?graph=graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "deleted": true,
      "error": false,
      "code": 200
    }
 



<a name="edges"></a>
 XMLMISSING POST /_api/blueprints/edges XMLMISSING get edges XMLMISSING 

 XMLMISSING POST /_api/blueprints/edges?graph= XMLMISSING graph-identifier XMLMISSING  XMLMISSING 

Returns a a cursor.

The call expects a JSON hash array as body to filter the edges:

<ul><li><tt>vertex</tt>: the identifier or name of a vertex. This selects inbound and outbound edges of a vertex. If a vertex is given the edge direction can be filterd by <tt>direction</tt>.</li><li><tt>direction</tt>: Filter for inbound (value "in") or outbound (value "out") edges. Default value is "any".</li><li><tt>labels</tt>: filter by an array of edge labels</li><li><tt>key</tt>: filter the by a key value pair</li><li><tt>value</tt>: the value of the <tt>key</tt></li><li><tt>batchSize</tt>: the batch size of the returned cursor</li></ul>




Select all edges

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/edges?graph=graph1
    {"batchSize" : 100}
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "90051519/93328319",
          "_rev": 93328319,
          "_key": "93328319",
          "_bidirectional": false,
          "_from": "89265087/92607423",
          "_to": "89265087/92672959",
          "$label": null,
          "$id": "edge2",
          "optional1": "val1b"
        },
        {
          "_id": "90051519/92935103",
          "_rev": 92935103,
          "_key": "92935103",
          "_bidirectional": false,
          "_from": "89265087/92410815",
          "_to": "89265087/92607423",
          "$label": null,
          "$id": "edge1",
          "optional1": "val1a"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }


Select of all inbound and outbound edges of a vertex.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/edges?graph=graph1
    {"batchSize" : 100, "vertex" : "id2"}
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "94311359/97194943",
          "_rev": 97194943,
          "_key": "97194943",
          "_bidirectional": false,
          "_from": "93524927/96670655",
          "_to": "93524927/96867263",
          "$label": null,
          "$id": "edge1",
          "optional1": "val1a"
        },
        {
          "_id": "94311359/97588159",
          "_rev": 97588159,
          "_key": "97588159",
          "_bidirectional": false,
          "_from": "93524927/96867263",
          "_to": "93524927/96932799",
          "$label": null,
          "$id": "edge2",
          "optional1": "val1b"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }


Select of all outbound edges of a vertex.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/edges?graph=graph1
    {"batchSize" : 100, "vertex" : "id2", "direction" : "out"}
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "102896575/106173375",
          "_rev": 106173375,
          "_key": "106173375",
          "_bidirectional": false,
          "_from": "102110143/105452479",
          "_to": "102110143/105518015",
          "$label": null,
          "$id": "edge2",
          "optional1": "val1b"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }


Select of all edges of a vertex by a label.

    > curl --data @- -X POST --dump - http://localhost:8529/_api/blueprints/edges?graph=graph1
    {"batchSize" : 100, "vertex" : "id2", "direction" : "in"}
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "98636735/101520319",
          "_rev": 101520319,
          "_key": "101520319",
          "_bidirectional": false,
          "_from": "97850303/100996031",
          "_to": "97850303/101192639",
          "$label": null,
          "$id": "edge1",
          "optional1": "val1a"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }
 

 


