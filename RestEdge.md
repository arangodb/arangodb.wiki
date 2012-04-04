# REST Interface for Documents

This is an introduction to AvocadoDB's REST interface for edges.

<hr>

 <ol><li><a href="RestEdge#wiki-1RestEdgeIntro">Documents, Identifiers, Handles</a> </li><li><a href="RestEdge#wiki-1RestEdgeResource">Address and ETag of an Edge</a> </li><li><a href="RestEdge#wiki-1RestEdgeHttp">Working with Edges using REST</a> <ol><li><a href="RestEdge#wiki-1RestEdgeRead">GET /document/<var>document-handle</var></a> </li><li><a href="RestEdge#wiki-1RestEdgeCreate">POST /edge?collection=<var>collection-identifier</var>&from=<var>from-handle</var>&to=<var>to-handle</var></a> </li><li><a href="RestEdge#wiki-1RestEdgeUpdate">PUT /document/<var>document-handle</var></a> </li><li><a href="RestEdge#wiki-1RestEdgeDelete">DELETE /document/<var>document-handle</var></a> </li><li><a href="RestEdge#wiki-1RestEdgeHead">HEAD /document/<var>document-handle</var></a> </li></ol>



  </li></ol>



 <hr>



<a name="1RestEdgeIntro"></a>

## Documents, Identifiers, Handles

<b>Edges</b>: Edges in AvocadoDB are special documents. In addition to the internal attributes <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_form</tt> and <tt>_to</tt>, which contain document handles namely the start-point and the end-point of the edge. 




<a name="1RestEdgeResource"></a>

## Address and ETag of an Edge

All documents in AvocadoDB have a document handle. This handle uniquely defines a document and is managed by AvocadoDB. All documents are found under the URI

<tt>[http://](http://)<em>server</em>:<em>port</em>/document/<em>document-handle</em></tt>

For edges you can use the special address

<tt>[http://](http://)<em>server</em>:<em>port</em>/edge/<em>document-handle</em></tt>

For example: Assume that the document handle, which is stored in the <tt>_id</tt> field of the edge, is <tt>7254820/362549736</tt>, then the URL of that edge is:

<tt>[http://localhost:8529/edge/7254820/362549736](http://localhost:8529/edge/7254820/362549736)</tt>

<a name="1RestEdgeHttp"></a>

## Working with Edges using REST

<a name="1RestEdgeRead"></a>
<b>GET /edge/<em>document-handle</em></b>

See <a href="RestDocument">REST Interface for Documents</a> for details.

<hr>



<a name="1RestEdgeCreate"></a>
 creates a document

<b>POST /document?collection=<em>collection-identifier</em>&from=<em>from-handle</em>&to=<em>to-handle</em></b>

Creates a new edge in the collection identified by the <em>collection-identifier</em>. A JSON representation of the document must be passed as the body of the POST request. The object handle of the start point must be passed in <em>from-handle</em>. The object handle of the end point must be passed in <em>to-handle</em>.

In all other respects the method works like <tt>POST /document</tt>, see <a href="RestDocument">REST Interface for Documents</a> for details.

If you request such an edge, the returned document will also contain the attributes <tt>_from</tt> and <tt>_to</tt>.

<b>Examples</b>



Create an edge:

    > curl --data @- -X POST --dump - http://localhost:8529/edge?collection=7848004&from=7848004/9289796&to=7848004/9355332
    { "e" : 1 }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    location: /document/7848004/9683012
    etag: "9683012"
    
    {
      "_rev": 9683012,
      "_id": "7848004/9683012",
      "error": false
    }


Read an edge:

    > curl -X GET --dump - http://localhost:8529/edge/7848004/9683012
    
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
 


 <hr>



<a name="1RestEdgeUpdate"></a>
<b>PUT /edge/<em>document-handle</em></b>

See <a href="RestDocument">REST Interface for Documents</a> for details.

<hr>



<a name="1RestEdgeDelete"></a>
<b>DELETE /edge/<em>document-handle</em></b>

See <a href="RestDocument">REST Interface for Documents</a> for details.

<hr>



<a name="1RestEdgeHead"></a>
<b>HEAD /document/<em>document-handle</em></b>

See <a href="RestDocument">REST Interface for Documents</a> for details. 


