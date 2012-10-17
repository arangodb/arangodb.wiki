# REST Interface for Edges

This is an introduction to ArangoDB's REST interface for edges.

AvocacadoDB offers also some graph functionality. A graph consists of nodes, edges and properties. ArangoDB stores the information how the nodes relate to each other aside from the properties.

So a graph data model always consists of two collections: the relations between the nodes in the graphs are stored in an "edges collection", the nodes in the graph are stored in documents in regular collections.

Example:<ul><li>the edge collection stores the information that a company's reception is sub-unit to the services unit and the services unit is sub-unit to the CEO. You would express this relationship with the <tt>_from</tt> and <tt>_to</tt> property</li></ul>


<ul><li>the "normal" collection stores all the properties about the reception, e.g. that 20 people are working there and the room number etc.</li></ul>


<tt>_from</tt> is the document handle of the linked vertex (incoming relation), <tt>_to</tt> is the document handle of the linked vertex (outgoing relation).

<hr>

<ul><li><a href="RestEdge">REST Interface for Edges</a> <ul><li><a href="RestEdge#wiki-1RestEdgeIntro">Documents, Identifiers, Handles</a> </li><li><a href="RestEdge#wiki-1RestEdgeResource">Address and ETag of an Edge</a> </li><li><a href="RestEdge#wiki-1RestEdgeHttp">Working with Edges using REST</a> <ul><li><a href="RestEdge#wiki-1RestEdgeRead">GET /_api/edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeCreate">POST /_api/edge?collection=collection-identifier&from=from-handle&to=to-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeUpdate">PUT /_api/edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeDelete">DELETE /_api/edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeHead">HEAD /_api/edge/document-handle</a> </li><li><a href="RestEdge#wiki-1RestEdgeEdges">GET /_api/edges/collection-identifier?vertex=vertex-handle&directory=direction</a> </li></ul>



  </li></ul>
</li></ul>



 <hr>

 

<a name="1RestEdgeIntro"></a>

## Documents, Identifiers, Handles

<b>Edge</b>: Edges in ArangoDB are special documents. In addition to the internal attributes <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_from</tt> and <tt>_to</tt>, which contain document handles namely the start-point and the end-point of the edge. 




<a name="1RestEdgeResource"></a>

## Address and ETag of an Edge

All documents in ArangoDB have a document handle. This handle uniquely defines a document and is managed by ArangoDB. All documents are found under the URI

<tt>[http://](http://)<em>server</em>:<em>port</em>/_api/document/<em>document-handle</em></tt>

For edges you can use the special address

<tt>[http://](http://)<em>server</em>:<em>port</em>/_api/edge/<em>document-handle</em></tt>

For example: Assume that the document handle, which is stored in the <tt>_id</tt> field of the edge, is <tt>7254820/362549736</tt>, then the URL of that edge is:

<tt>[http://localhost:8529/_api/edge/7254820/362549736](http://localhost:8529/_api/edge/7254820/362549736)</tt>

<a name="1RestEdgeHttp"></a>

## Working with Edges using REST

<a name="1RestEdgeRead"></a>


<hr>

<em>GET /_api/edge</em> (reads an edge)<hr>



<b>GET /_api/edge/<em>document-handle</em></b>

See <a href="RestDocument">REST Interface for Documents</a> for details.

<a name="1RestEdgeCreate"></a>


<hr>

<em>POST /_api/edge</em> (creates an edge)<hr>



<b>POST /_api/edge?collection=<em>collection-identifier</em>&from=<em>from-handle</em>&to=<em>to-handle</em></b>

Creates a new edge in the collection identified by the <em>collection-identifier</em>. A JSON representation of the document must be passed as the body of the POST request. The object handle of the start point must be passed in <em>from-handle</em>. The object handle of the end point must be passed in <em>to-handle</em>.

In all other respects the method works like <tt>POST /document</tt>, see <a href="RestDocument">REST Interface for Documents</a> for details.

If you request such an edge, the returned document will also contain the attributes <tt>_from</tt> and <tt>_to</tt>.

<b>Examples</b>



Create an edge:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/edge?collection=7848004&from=7848004/9289796&to=7848004/9355332
    { "e" : 1 }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /_api/document/7848004/9683012
    etag: "9683012"
    
    {
      "_rev": 9683012,
      "_id": "7848004/9683012",
      "error": false
    }


Read an edge:

    > curl -X GET --dump - http://localhost:8529/_api/edge/7848004/9683012
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    etag: "9683012"
    
    {
      "_from": "7848004/9289796",
      "_rev": 9683012,
      "_to": "7848004/9355332",
      "_id": "7848004/9683012",
      "e": 1
    }
 




<a name="1RestEdgeUpdate"></a>


<hr>

<em>PUT /_api/edge</em> (updates an edge)<hr>



<b>PUT /_api/edge/<em>document-handle</em></b>

See <a href="RestDocument">REST Interface for Documents</a> for details.

<a name="1RestEdgeDelete"></a>


<hr>

<em>DELETE /_api/edge</em> (deletes an edge)<hr>



<b>DELETE /_api/edge/<em>document-handle</em></b>

See <a href="RestDocument">REST Interface for Documents</a> for details.

<a name="1RestEdgeHead"></a>


<hr>

<em>GET /_api/edge</em> (reads an edge header)<hr>



<b>HEAD /_api/edge/<em>document-handle</em></b>

See <a href="RestDocument">REST Interface for Documents</a> for details.

<a name="1RestEdgeEdges"></a>


<hr>

<em>GET /_api/edges</em> (reads in- or outbound edges)<hr>



<b>GET /_api/edges/<em>collection-identifier</em>?vertex=<em>vertex-handle</em>&direction=any</b>

Returns the list of edges starting or ending in the vertex identified by <em>vertex-handle</em>.

<b>GET /_api/edges/<em>collection-identifier</em>?vertex=<em>vertex-handle</em>&direction=in</b>

Returns the list of edges ending in the vertex identified by <em>vertex-handle</em>.

<b>GET /_api/edges/<em>collection-identifier</em>?vertex=<em>vertex-handle</em>&direction=out</b>

Returns the list of edges starting in the vertex identified by <em>vertex-handle</em>.

<b>Examples</b>



Any direction

    > curl -X GET --dump - http://localhost:8529/_api/edges/17501660?vertex=17501660/18419164
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "edges": [
        {
          "_from": "17501660/18419164",
          "_rev": 19140060,
          "_to": "17501660/19008988",
          "_id": "17501660/19140060"
        },
        {
          "_from": "17501660/18419164",
          "_rev": 19336668,
          "_to": "17501660/19008988",
          "_id": "17501660/19336668",
          "e": 1
        },
        {
          "_from": "17501660/19008988",
          "_rev": 19402204,
          "_to": "17501660/18419164",
          "_id": "17501660/19402204",
          "e": 2
        }
      ],
      "code": 200,
      "error": false
    }


In edges

    > curl -X GET --dump - http://localhost:8529/_api/edges/17501660?vertex=17501660/18419164&direction=in
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "edges": [
        {
          "_from": "17501660/19008988",
          "_rev": 19402204,
          "_to": "17501660/18419164",
          "_id": "17501660/19402204",
          "e": 2
        }
      ],
      "code": 200,
      "error": false
    }


Out edges

    > curl -X GET --dump - http://localhost:8529/_api/edges/17501660?vertex=17501660/18419164&direction=out
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "edges": [
        {
          "_from": "17501660/18419164",
          "_rev": 19336668,
          "_to": "17501660/19008988",
          "_id": "17501660/19336668",
          "e": 1
        },
        {
          "_from": "17501660/18419164",
          "_rev": 19140060,
          "_to": "17501660/19008988",
          "_id": "17501660/19140060"
        }
      ],
      "code": 200,
      "error": false
    }
 


 


