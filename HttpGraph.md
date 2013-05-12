# HTTP Interface for Graphs

 <a href="HttpTransactions">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpImport">next</a> 


<ul><li><a href="HttpGraph">HTTP Interface for Graphs</a>
<ul><li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-graph">POST /_api/graph</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-GET#wiki-graph#wiki-graph">GET /_api/graph</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-DELETE#wiki-graph#wiki-graph">DELETE /_api/graph</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-vertex">POST /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-GET#wiki-graph#wiki-vertex">GET /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-PUT#wiki-graph#wiki-vertex">PUT /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-PATCH#wiki-graph#wiki-vertex">PATCH /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-DELETE#wiki-graph#wiki-vertex">DELETE /_api/graph/graph-name/vertex</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-vertices">POST /_api/graph/graph-name/vertices</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-edge">POST /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-GET#wiki-graph#wiki-edge">GET /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-PUT#wiki-graph#wiki-edge">PUT /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-PATCH#wiki-graph#wiki-edge">PATCH /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-DELETE#wiki-graph#wiki-edge">DELETE /_api/graph/graph-name/edge</a></li>
<li><a href="HttpGraph#wiki-1A#wiki-JSF#wiki-POST#wiki-graph#wiki-edges">POST /_api/graph/graph-name/edges</a> </li>
</ul>
</li>
</ul>


 <a name="graph"></a>


 <tt>POST /_api/graph</tt> - create graph



waitForSync (boolean,optional) Wait until document has been sync to disk.

graph (json,required) The call expects a JSON hash array as body with the following attributes: <tt>_key</tt>: The name of the new graph. <tt>vertices</tt>: The name of the vertices collection. <tt>edges</tt>: The name of the egde collection.

 Creates a new graph.

Returns an object with an attribute <tt>graph</tt> containing a list of all graph properties.



 is returned if the graph was created sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the graph was created sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if it failed. The response body contains an error document in this case.





    > curl --data @- -X POST --dump - http://localhost:8529/_api/graph
    {"_key" : "graph1", "vertices" : "v", "edges" : "e"}
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    etag: 11767958
    
    {
      "graph": {
        "_id": "_graphs/graph1",
        "_rev": "11767958",
        "_key": "graph1",
        "vertices": "v",
        "edges": "e"
      },
      "error": false,
      "code": 201
    }
 

<a name="graph"></a>


 <tt>GET /_api/graph</tt> - get graph properties



rev (string,optional) Revision of a graph



If-None-Match (string,optional) If the "If-None-Match" header is given, then it must contain exactly one etag. The document is returned, if it has a different revision than the given etag. Otherwise a <tt>HTTP 304</tt> is returned.

If-Match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.



Returns an object with an attribute <tt>graph</tt> containing a list of all graph properties.



 is returned if the graph was found

 is returned if the graph was not found. The response body contains an error document in this case.

 "If-None-Match" header is given and the current graph has not a different version

 "If-Match" header or <tt>rev</tt> is given and the current graph has a different version



get graph by name



    > curl -X GET --dump - http://localhost:8529/_api/graph/graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: 11767958
    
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



waitForSync (boolean,optional) Wait until document has been sync to disk.

rev (string,optional) Revision of a graph



If-Match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Deletes graph, edges and vertices



 is returned if the graph was deleted

 is returned if the graph was not found. The response body contains an error document in this case.

 "If-Match" header or <tt>rev</tt> is given and the current graph has a different version





    > curl -X DELETE --dump - http://localhost:8529/_api/graph/graph1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "deleted": true,
      "error": false,
      "code": 200
    }
 

<a name="vertex"></a>


 <tt>POST /_api/graph/<tt>graph-name</tt>/vertex</tt> - create vertex



graph-name (string,required) The name of the graph



waitForSync (boolean,optional) Wait until document has been sync to disk.

vertex (json,required) The call expects a JSON hash array as body with the vertex properties:
<ul><li><tt>_key</tt>: The name of the vertex (optional).</li>
<li>further optional attributes.</li>
</ul>


 Creates a vertex in a graph.

Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.



 is returned if the graph was created sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the graph was created sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.





    > curl --data @- -X POST --dump - http://localhost:8529/_api/graph/graph1/vertex
    {"_key" : "v1", "optional1" : "val1", "optional2" : "val2"}
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    etag: 24332177
    
    {
      "vertex": {
        "_id": "v/v1",
        "_rev": "24332177",
        "_key": "v1",
        "optional1": "val1",
        "optional2": "val2"
      },
      "error": false,
      "code": 201
    }
 

<a name="vertex"></a>


 <tt>GET /_api/graph/<tt>graph-name</tt>/vertex</tt> - get vertex



graph-name (string,required) The name of the graph



rev (string,optional) Revision of a vertex



If-None-Match (string,optional) If the "If-None-Match" header is given, then it must contain exactly one etag. The document is returned, if it has a different revision than the given etag. Otherwise a <tt>HTTP 304</tt> is returned.

If-Match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.



 is returned if the graph was found

 "If-Match" header is given and the current graph has not a different version

 is returned if the graph or vertex was not found. The response body contains an error document in this case.

 "If-None-Match" header or <tt>rev</tt> is given and the current graph has a different version



get vertex properties by name



    > curl -X GET --dump - http://localhost:8529/_api/graph/graph1/vertex/v1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: 24332177
    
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


 <tt>PUT /_api/graph/<tt>graph-name</tt>/vertex</tt> - update vertex



graph-name (string,required) The name of the graph



waitForSync (boolean,optional) Wait until vertex has been sync to disk.

rev (string,optional) Revision of a vertex

vertex (json,required) The call expects a JSON hash array as body with the new vertex properties.



if-match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is updated, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Replaces the vertex properties.

Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.



 is returned if the vertex was updated sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the vertex was updated sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the graph or the vertex was not found. The response body contains an error document in this case.

 "If-Match" header or <tt>rev</tt> is given and the current vertex has a different version





    > curl --data @- -X PUT --dump - http://localhost:8529/_api/graph/graph1/vertex/v1
    {"optional1" : "val2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: 24332190
    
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


 <tt>PATCH /_api/graph/<tt>graph-name</tt>/vertex</tt> - update vertex



graph-name (string,required) The name of the graph



waitForSync (boolean,optional) Wait until vertex has been sync to disk.

rev (string,optional) Revision of a vertex

keepNull (boolean,optional) Modify the behavior of the patch command to remove any attribute

graph (json,required) The call expects a JSON hash array as body with the properties to patch.



if-match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is updated, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Partially updates the vertex properties.

Setting an attribute value to <tt>null</tt> in the patch document will cause a value of <tt>null</tt> be saved for the attribute by default. If the intention is to delete existing attributes with the patch command, the URL parameter <tt>keepNull</tt> can be used with a value of <tt>false</tt>. This will modify the behavior of the patch command to remove any attributes from the existing document that are contained in the patch document with an attribute value of <tt>null</tt>. Returns an object with an attribute <tt>vertex</tt> containing a list of all vertex properties.



 is returned if the vertex was updated sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the vertex was updated sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the graph or the vertex was not found. The response body contains an error document in this case.

 "If-Match" header or <tt>rev</tt> is given and the current vertex has a different version





    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/graph/graph1/vertex/v1
    {"optional2" : "vertexPatch2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: 24332193
    
    {
      "vertex": {
        "_id": "v/v1",
        "_rev": "24332193",
        "_key": "v1",
        "optional1": "val2",
        "optional2": "vertexPatch2"
      },
      "error": false,
      "code": 200
    }
    
    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/graph/graph1/vertex/v1?keepNull=false
    {"optional2" : null}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: 24332199
    
    {
      "vertex": {
        "_id": "v/v1",
        "_rev": "24332199",
        "_key": "v1",
        "optional1": "val2"
      },
      "error": false,
      "code": 200
    }
 

<a name="vertex"></a>


 <tt>DELETE /_api/graph/<tt>graph-name</tt>/vertex</tt> - delete vertex



graph-name (string,required) The name of the graph



waitForSync (boolean,optional) Wait until document has been sync to disk.

rev (string,optional) Revision of a vertex



If-Match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Deletes vertex and all in and out edges of the vertex



 is returned if the vertex was deleted

 is returned if the graph or the vertex was not found. The response body contains an error document in this case.

 "If-Match" header or <tt>rev</tt> is given and the current vertex has a different version





    > curl -X DELETE --dump - http://localhost:8529/_api/graph/graph1/vertex/v1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "deleted": true,
      "error": false,
      "code": 200
    }
 

<a name="edge"></a>


 <tt>POST /_api/graph/<tt>graph-name</tt>/edge</tt> - create edge



graph-name (string,required) The name of the graph



waitForSync (boolean,optional) Wait until edge has been sync to disk.

edge (json,required) The call expects a JSON hash array as body with the edge properties:

 Creates an edge in a graph.

The call expects a JSON hash array as body with the edge properties:


<ul><li><tt>_key</tt>: The name of the edge.</li>
<li><tt>_from</tt>: The name of the from vertex.</li>
<li><tt>_to</tt>: The name of the to vertex.</li>
<li><tt>$label</tt>: A label for the edge (optional).</li>
<li>further optional attributes.</li>
</ul>


Returns an object with an attribute <tt>edge</tt> containing the list of all edge properties.



 is returned if the edge was created sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the edge was created sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.





    > curl --data @- -X POST --dump - http://localhost:8529/_api/graph/graph1/edge
    {"_key" : "edge1", "_from" : "vert2", "_to" : "vert1", "optional1" : "val1"}
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    etag: 57595366
    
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
      "code": 201
    }
 

<a name="edge"></a>


 <tt>GET /_api/graph/<tt>graph-name</tt>/edge</tt> - get edge



graph-name (string,required) The name of the graph



rev (string,optional) Revision of an edge



if-none-match (string,optional) If the "If-None-Match" header is given, then it must contain exactly one etag. The document is returned, if it has a different revision than the given etag. Otherwise a <tt>HTTP 304</tt> is returned.

if-match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Returns an object with an attribute <tt>edge</tt> containing a list of all edge properties.



 is returned if the edge was found

 "If-Match" header is given and the current edge has not a different version

 is returned if the graph or edge was not found. The response body contains an error document in this case.

 "If-None-Match" header or <tt>rev</tt> is given and the current edge has a different version





    > curl -X GET --dump - http://localhost:8529/_api/graph/graph1/edge/edge1
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: 57595366
    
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


 <tt>PUT /_api/graph/<tt>graph-name</tt>/edge</tt> - update edge



graph-name (string,required) The name of the graph



waitForSync (boolean,optional) Wait until edge has been sync to disk.

rev (string,optional) Revision of an edge

edge (json,required) The call expects a JSON hash array as body with the new edge properties.



if-match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Replaces the optional edge properties.

The call expects a JSON hash array as body with the new edge properties.

Returns an object with an attribute <tt>edge</tt> containing a list of all edge properties.



 is returned if the edge was updated sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the edge was updated sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the graph or the edge was not found. The response body contains an error document in this case.

 "If-Match" header or <tt>rev</tt> is given and the current edge has a different version





    > curl --data @- -X PUT --dump - http://localhost:8529/_api/graph/graph1/edge/edge1
    {"optional2" : "val2"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: 57595391
    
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


 <tt>PATCH /_api/graph/<tt>graph-name</tt>/edge</tt> - update edge



graph-name (string,required) The name of the graph



waitForSync (boolean,optional) Wait until edge has been sync to disk.

rev (string,optional) Revision of an edge

keepNull (boolean,optional) Modify the behavior of the patch command to remove any attribute

edge-properties (json,required) The call expects a JSON hash array as body with the properties to patch.



if-match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Partially updates the edge properties.

Setting an attribute value to <tt>null</tt> in the patch document will cause a value of <tt>null</tt> be saved for the attribute by default. If the intention is to delete existing attributes with the patch command, the URL parameter <tt>keepNull</tt> can be used with a value of <tt>false</tt>. This will modify the behavior of the patch command to remove any attributes from the existing document that are contained in the patch document with an attribute value of <tt>null</tt>.

Returns an object with an attribute <tt>edge</tt> containing a list of all edge properties.



 is returned if the edge was updated sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the edge was updated sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the graph or the edge was not found. The response body contains an error document in this case.

 "If-Match" header or <tt>rev</tt> is given and the current edge has a different version





    > curl --data @- -X PATCH --dump - http://localhost:8529/_api/graph/graph1/edge/edge1
    {"optional3" : "val3"}
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: 57595398
    
    {
      "edge": {
        "_id": "e/edge1",
        "_rev": "57595398",
        "_key": "edge1",
        "_from": "v/vert2",
        "_to": "v/vert1",
        "$label": null,
        "optional2": "val2",
        "optional3": "val3"
      },
      "error": false,
      "code": 200
    }
 

<a name="edge"></a>


 <tt>DELETE /_api/graph/<tt>graph-name</tt>/edge</tt> - delete edge



graph-name (string,required) The name of the graph



waitForSync (boolean,optional) Wait until edge has been sync to disk.

rev (string,optional) Revision of an edge



if-match (string,optional) If the "If-Match" header is given, then it must contain exactly one etag. The document is returned, if it has the same revision ad the given etag. Otherwise a <tt>HTTP 412</tt> is returned. As an alternative you can supply the etag in an attribute <tt>rev</tt> in the URL.

 Deletes an edge of the graph



 is returned if the edge was deletd sucessfully and <tt>waitForSync</tt> was <tt>true</tt>.

 is returned if the edge was deleted sucessfully and <tt>waitForSync</tt> was <tt>false</tt>.

 is returned if the graph or the edge was not found. The response body contains an error document in this case.

 "If-Match" header or <tt>rev</tt> is given and the current edge has a different version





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


 <tt>POST /_api/graph/<tt>graph-name</tt>/vertices/<tt>vertice-name</tt></tt> - get vertices



graph-name (string,required) The name of the graph

graph (json,required) The call expects a JSON hash array as body to filter the result:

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




 is returned if the cursor was created



Select all vertices



    > curl --data @- -X POST --dump - http://localhost:8529/_api/grap/graph1/vertices/id2
    {"batchSize" : 100, "filter" : { "direction" : "any" }}
    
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


Select vertices by direction and property filter



    > curl --data @- -X POST --dump - http://localhost:8529/_api/grap/graph1/vertices/id2
    {
      "batchSize" : 100, 
      limit : 10, 
      count : true, 
      "filter" : { 
        "direction" : "out", 
        "properties" : [
          {
            "key" : "optional1",
            "value" : "val1",
            "compare" : "=="
          },
          {
            "key" : "optional2",
            "value" : 2,
            "compare" : "=="
          }
        ]
      }
    }
    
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
      "count" : 1,
      "code": 201
    }
 

<a name="edges"></a>


<a name="edges"></a>


 <tt>POST /_api/graph/<tt>graph-name</tt>/edges/<tt>vertex-name</tt></tt> - get edges



graph-name (string,required) The name of the graph

vertex-name (string,required) The name of the vertex

edge-properties (json,required) The call expects a JSON hash array as body to filter the result:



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




 is returned if the cursor was created



Select all edges



    > curl --data @- -X POST --dump - http://localhost:8529/_api/graph/graph1/edges/id2
    {"batchSize" : 100, "filter" : { "direction" : "any" }}
    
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
 


