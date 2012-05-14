# Handling Edges

This is an introduction to ArangoDB's interface for edges and how handle edges from the JavaScript shell <tt>arangosh</tt>. For other languages see the corresponding language API.

<hr>

<ul><li><a href="ShellEdge">Handling Edges</a> <ul><li><a href="ShellEdge#wiki-1ShellEdgeIntro">Edges, Identifiers, Handles</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeShell">Working with Edges</a> <ul><li><a href="ShellEdge#wiki-1ShellEdgeCreate">edge-collection.save</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeEdges">edge-collection.edges</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeInEdges">edge-collection.inEdges</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeOutEdges">edge-collection.outEdges</a> </li></ul>



  </li></ul>
</li></ul>



<hr>

 

<a name="1ShellEdgeIntro"></a>

## Edges, Identifiers, Handles

<b>Edge</b>: Edges in ArangoDB are special documents. In addition to the internal attributes <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_form</tt> and <tt>_to</tt>, which contain document handles namely the start-point and the end-point of the edge. 




<b>Edge Collection</b>: Edge collections are special collection where edge documents live. Instead of using <tt>db</tt>, one must use <tt>edges</tt> to access the edge collection. 




<a name="1ShellEdgeShell"></a>

## Working with Edges

<a name="1ShellEdgeCreate"></a>
 <hr>

<tt>&lt;b><em>edge-collection</em>.save(<em>from</em>, <em>to</em>, <em>document</em>)</b></tt><hr>

 Saves a new edge and returns the document-handle. <em>from</em> and <em>to</em> must be documents or document references.

<b>Examples</b>



    arango> v1 = db.vertex.save({ name : "vertex 1" });
    { "_id" : "86294/1528086", "_rev" : 1528086 }
    arango> v2 = db.vertex.save({ name : "vertex 2" });
    { "_id" : "86294/1593622", "_rev" : 1593622 }
    arango> e1 = edges.relation.save(v1, v2, { label : "knows" });
    { "_id" : "1659158/3100950", "_rev" : 3100950 }
    arango> edges._document(e1);
    { "_id" : "1659158/3100950", "_rev" : 3100950, "_from" : "86294/1528086", "_to" : "86294/1593622", "label" : "knows" }
  




<a name="1ShellEdgeEdges"></a>
 <hr>

<tt>&lt;b><em>edge-collection</em>.edges(<em>vertex</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges starting from (outbound) or ending in (inbound) <em>vertex</em>.

<hr>

<tt>&lt;b><em>edge-collection</em>.edges(<em>vertices</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges starting from (outbound) or ending in (inbound) a document from <em>vertices</em>, which must a list of documents or document handles.

<b>Examples</b>



    arango> edges.relation.edges("86294/1593622");
    [
      {
        "_id" : "1659158/3100950", 
        "_rev" : 3100950, 
        "_from" : "86294/1528086",
        "_to" : "86294/1593622", 
        "label" : "knows"
      }
    ]
 




<a name="1ShellEdgeInEdges"></a>
 <hr>

<tt>&lt;b><em>edge-collection</em>.inEdges(<em>vertex</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges ending in (inbound) <em>vertex</em>.

<hr>

<tt>&lt;b><em>edge-collection</em>.inEdges(<em>vertices</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges ending in (inbound) a document from <em>vertices</em>, which must a list of documents or document handles.

<b>Examples</b>



    arango> edges.relation.inEdges("86294/1528086");
    [ ]
    arango> edges.relation.inEdges("86294/1593622");
    [
      {
        "_id" : "1659158/3100950",
        "_rev" : 3100950, 
        "_from" : "86294/1528086",
        "_to" : "86294/1593622",
        "label" :
        "knows"
      }
    ]
 




<a name="1ShellEdgeOutEdges"></a>
 <hr>

<tt>&lt;b><em>edge-collection</em>.outEdges(<em>vertex</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges starting from (outbound) <em>vertices</em>.

<hr>

<tt>&lt;b><em>edge-collection</em>.outEdges(<em>vertices</em>)</b></tt><hr>

 The <tt>edges</tt> operator finds all edges starting from (outbound) a document from <em>vertices</em>, which must a list of documents or document handles.

<b>Examples</b>



    arango> edges.relation.outEdges("86294/1528086");
    [
      {
        "_id" : "1659158/3100950",
        "_rev" : 3100950,
        "_from" : "86294/1528086",
        "_to" : "86294/1593622",
        "label" :
        "knows"
      }
    ]
    arango> edges.relation.outEdges("86294/1593622");
    [ ]
 


 


