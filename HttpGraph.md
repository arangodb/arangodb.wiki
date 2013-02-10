# HTTP Interface for Graphs

<a name="graph"></a>


 <tt>POST /_api/graph</tt> - create graph

 <tt>POST /_api/graph</tt>

Creates a new graph.

The call expects a JSON hash array as body with the following attributes:


<ul><li><tt>_key</tt>: The name of the new graph.</li>
<li><tt>vertices</tt>: The name of the vertices collection.</li>
<li><tt>edges</tt>: The name of the egde collection.</li>
</ul>


Returns an object with an attribute <tt>graph</tt> containing a list of all graph properties.





    > curl --data @- -X POST --dump - http://localhost:8529/_api/graph
    {"_key" : "graph1", "vertices" : "v", "edges" : "e"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "graph": {
        "_id": "_graphs/graph1",
        "_rev": "11767958",
        "_key": "graph1",
        "vertices": "v",
        "edges": "e"
      },
      "error": false,
      "code": 200
    }
 

<a name="graph"></a>


 <tt>GET /_api/graph</tt> - get graph properties

 <tt>GET /_api/graph/<tt>graph-name</tt> </tt>

Returns an object with an attribute <tt>graph</tt> containing a list of all graph properties. 

get graph by name



    > curl -X GET --dump - http://localhost:8529/_api/graph/graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "graph": {
        "_id": "_graphs/graph1",
        "_rev": "11767958",
        "_key": "graph1",
        "vertices": "v",
        "edges": "e"
      },
      "error": false,
      "code": 200
    }
 

<a name="graph"></a>


 <tt>DELETE /_api/graph</tt> - delete graph

 <tt>DELETE /_api/graph/<tt>graph-name</tt> </tt>

Deletes graph, edges and vertices





    > curl -X DELETE --dump - http://localhost:8529/_api/graph/graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "deleted": true,
      "error": false,
      "code": 200
    }
 

<a name="vertex"></a>


 <tt>POST /_api/graph/<tt>graph-name</tt>/vertex </tt> - create vertex

 <tt>POST /_api/graph/<tt>graph-name</tt>/vertex </tt>

Creates a vertex in a graph.

The call expects a JSON hash array as body with the vertex properties:


<ul><li><tt>_key</tt>: The name of the vertex (optional).</li>
<li>further optional attributes.</li>
</ul>


Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.





    > curl --data @- -X POST --dump - http://localhost:8529/_api/graph/graph1/vertex
    {"_key" : "v1", "optional1" : "val1", "optional2" : "val2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "vertex": {
        "_id": "v/v1",
        "_rev": "24332177",
        "_key": "v1",
        "optional1": "val1",
        "optional2": "val2"
      },
      "error": false,
      "code": 200
    }
 

<a name="vertex"></a>


 <tt>GET /_api/graph/<tt>graph-name</tt>/vertex </tt> - get vertex

 <tt>GET /_api/graph/<tt>graph-name</tt>/vertex/ <tt>vertex-name</tt> </tt>

Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.



get vertex properties by name



    > curl -X GET --dump - http://localhost:8529/_api/graph/graph1/vertex/v1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "vertex": {
        "_id": "v/v1",
        "_rev": "24332177",
        "_key": "v1",
        "optional1": "val1",
        "optional2": "val2"
      },
      "error": false,
      "code": 200
    }
 

<a name="vertex"></a>


 <tt>PUT /_api/graph/<tt>graph-name</tt>/vertex </tt> - update vertex

 <tt>PUT /_api/graph/<tt>graph-name</tt>/vertex/ <tt>vertex-name</tt> </tt>

Replaces the vertex properties.

The call expects a JSON hash array as body with the new vertex properties.

Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.





    > curl --data @- -X PUT --dump - http://localhost:8529/_api/graph/graph1/vertex/v1
    {"optional1" : "val2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "vertex": {
        "_id": "v/v1",
        "_rev": "24332190",
        "_key": "v1",
        "optional1": "val2"
      },
      "error": false,
      "code": 200
    }
 

<a name="vertex"></a>


 <tt>DELETE /_api/graph/<tt>graph-name</tt>/vertex </tt> - delete vertex

 <tt>DELETE /_api/graph/<tt>graph-name</tt>/vertex/ <tt>vertex-name</tt> </tt>

Deletes vertex and all in and out edges of the vertex





    > curl -X DELETE --dump - http://localhost:8529/_api/graph/graph1/vertex/v1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "deleted": true,
      "error": false,
      "code": 200
    }
 

<a name="edge"></a>


 <tt>POST /_api/graph/<tt>graph-name</tt>/edge </tt> - create edge

 <tt>POST /_api/graph/<tt>graph-name</tt>/edge </tt>

Creates an edge in a graph.

The call expects a JSON hash array as body with the edge properties:


<ul><li><tt>_key</tt>: The name of the edge.</li>
<li><tt>_from</tt>: The name of the from vertex.</li>
<li><tt>_to</tt>: The name of the to vertex.</li>
<li><tt>$label</tt>: A label for the edge (optional).</li>
<li>further optional attributes.</li>
</ul>


Returns an object with an attribute <tt>edge</tt> containing the list of all edge properties.





    > curl --data @- -X POST --dump - http://localhost:8529/_api/graph/graph1/edge
    {"_key" : "edge1", "_from" : "vert2", "_to" : "vert1", "optional1" : "val1"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "edge": {
        "_id": "e/edge1",
        "_rev": "57595366",
        "_key": "edge1",
        "_from": "v/vert2",
        "_to": "v/vert1",
        "$label": null,
        "optional1": "val1"
      },
      "error": false,
      "code": 200
    }
 

<a name="edge"></a>


 <tt>GET /_api/graph/<tt>graph-name</tt>/edge </tt> - get edge

 <tt>GET /_api/graph/<tt>graph-name</tt>/edge/ <tt>edge-name</tt> </tt>

Returns an object with an attribute <tt>edge</tt> containing a list of all edge properties.





    > curl -X GET --dump - http://localhost:8529/_api/graph/graph1/edge/edge1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "edge": {
        "_id": "e/edge1",
        "_rev": "57595366",
        "_key": "edge1",
        "_from": "v/vert2",
        "_to": "v/vert1",
        "$label": null,
        "optional1": "val1"
      },
      "error": false,
      "code": 200
    }
 

<a name="edge"></a>


 <tt>PUT /_api/graph/<tt>graph-name</tt>/edge </tt> - update edge

 <tt>PUT /_api/graph/<tt>graph-name</tt>/edge/ <tt>edge-name</tt> </tt>

Replaces the optional edge properties.

The call expects a JSON hash array as body with the new edge properties.

Returns an object with an attribute <tt>edge</tt> containing a list of all edge properties.





    > curl --data @- -X PUT --dump - http://localhost:8529/_api/graph/graph1/edge/edge1
    {"optional2" : "val2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "edge": {
        "_id": "e/edge1",
        "_rev": "57595391",
        "_key": "edge1",
        "_from": "v/vert2",
        "_to": "v/vert1",
        "$label": null,
        "optional2": "val2"
      },
      "error": false,
      "code": 200
    }
 

<a name="edge"></a>


 <tt>DELETE /_api/graph/<tt>graph-name</tt>/edge </tt> - delete edge

 <tt>DELETE /_api/graph/<tt>graph-name</tt>/edge/ <tt>edge-name</tt> </tt>

Deletes an edge of the graph





    > curl -X DELETE --dump - http://localhost:8529/_api/graph/graph1/edge/edge1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "deleted": true,
      "error": false,
      "code": 200
    }
 

<a name="vertices"></a>


<a name="vertices"></a>


 <tt>POST /_api/graph/<tt>graph-name</tt>/vertices/ <tt>vertice-name</tt> </tt> - get vertices

 <tt>POST /_api/graph/<tt>graph-name</tt>/vertices/ <tt>vertice-name</tt> </tt>

Returns a cursor.

The call expects a JSON hash array as body to filter the result:


<ul><li><tt>batchSize</tt>: the batch size of the returned cursor</li>
<li><tt>limit</tt>: limit the result size</li>
<li><tt>count</tt>: return the total number of results (default "false")</li>
<li><tt>filter</tt>: a optional filter</li>
</ul>


The attributes of filter
<ul><li><tt>direction</tt>: Filter for inbound (value "in") or outbound (value "out") neighbors. Default value is "any".</li>
<li><tt>labels</tt>: filter by an array of edge labels (empty array means no restriction)</li>
<li><tt>properties</tt>: filter neighbors by an array of edge properties</li>
</ul>


The attributes of a property filter
<ul><li><tt>key</tt>: filter the result vertices by a key value pair</li>
<li><tt>value</tt>: the value of the <tt>key</tt></li>
<li><tt>compare</tt>: a compare operator</li>
</ul>




Select all vertices



    > curl --data @- -X POST --dump - http://localhost:8529/_api/grap/graph1/vertices/id2
    {"batchSize" : 100 }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "v/id3",
          "_rev": "47810529",
          "_key": "id3",
          "optional2": 2,
          "optional1": "val1"
        },
        {
          "_id": "v/id1",
          "_rev": "47548385",
          "_key": "id1",
          "optional2": 1,
          "optional1": "val1"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }
    
    > curl --data @- -X POST --dump - http://localhost:8529/_api/grap/graph1/vertices/id2
    {"batchSize" : 100, "filter" : { "direction" : "out" } }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "v/id3",
          "_rev": "47810529",
          "_key": "id3",
          "optional2": 2,
          "optional1": "val1"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }
 

<a name="edges"></a>


<a name="edges"></a>


 <tt>POST /_api/graph/<tt>graph-name</tt>/edges/ <tt>vertex-name</tt> </tt> - get edges

 <tt>POST /_api/graph/<tt>graph-name</tt>/edges/ <tt>vertex-name</tt> </tt>

Returns a cursor.

The call expects a JSON hash array as body to filter the result:


<ul><li><tt>batchSize</tt>: the batch size of the returned cursor</li>
<li><tt>limit</tt>: limit the result size</li>
<li><tt>count</tt>: return the total number of results (default "false")</li>
<li><tt>filter</tt>: a optional filter</li>
</ul>


The attributes of filter
<ul><li><tt>direction</tt>: Filter for inbound (value "in") or outbound (value "out") neighbors. Default value is "any".</li>
<li><tt>labels</tt>: filter by an array of edge labels</li>
<li><tt>properties</tt>: filter neighbors by an array of properties</li>
</ul>


The attributes of a property filter
<ul><li><tt>key</tt>: filter the result vertices by a key value pair</li>
<li><tt>value</tt>: the value of the <tt>key</tt></li>
<li><tt>compare</tt>: a compare operator</li>
</ul>




Select all edges



    > curl --data @- -X POST --dump - http://localhost:8529/_api/graph/graph1/edges/id2
    {"batchSize" : 100}
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "result": [
        {
          "_id": "e/edge1",
          "_rev": "125407382",
          "_key": "edge1",
          "_from": "v/id1",
          "_to": "v/id2",
          "$label": null,
          "optional1": "val1a"
        },
        {
          "_id": "e/edge2",
          "_rev": "125800598",
          "_key": "edge2",
          "_from": "v/id2",
          "_to": "v/id3",
          "$label": null,
          "optional1": "val1b"
        }
      ],
      "hasMore": false,
      "error": false,
      "code": 201
    }
 


