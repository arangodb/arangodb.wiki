# Handling Edges



This is an introduction to ArangoDB's interface for edges and how handle edges from the JavaScript shell <tt>arangosh</tt>. For other languages see the corresponding language API.

<ul><li><a href="ShellEdge">Handling Edges</a> <ul><li><a href="ShellEdge#wiki-1ShellEdgeIntro">Edges, Identifiers, Handles</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeShell">Working with Edges</a> <ul><li><a href="ShellEdge#wiki-1ShellEdgeCreate">edge-collection.save</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeEdges">edge-collection.edges</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeInEdges">edge-collection.inEdges</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeOutEdges">edge-collection.outEdges</a> </li></ul>


  </li></ul>
</li></ul>


  

<a name="1ShellEdgeIntro"></a>

## Edges, Identifiers, Handles

  Edge  : Edges in ArangoDB are special documents. In addition to the internal attributes <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_from</tt> and <tt>_to</tt>, which contain document handles, namely the start-point and the end-point of the edge. 



  Edge Collection  : Edge collections are special collection where edge documents live. 



<a name="1ShellEdgeShell"></a>

## Working with Edges

<a name="1ShellEdgeCreate"></a>
    edge-collection  .save(  from  ,   to  ,   document  )  

Saves a new edge and returns the document-handle.   from   and   to   must be documents or document references.

    edge-collection  .save(  from  ,   to  ,   document  ,   waitForSync  )  

The optional   waitForSync   parameter can be used to force synchronisation of the document creation operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the   waitForSync   parameter can be used to force synchronisation of just specific operations. To use this, set the   waitForSync   parameter to <tt>true</tt>. If the   waitForSync   parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The   waitForSync   parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.



    arango> v1 = db.vertex.save({ name : "vertex 1" });
    { "_id" : "86294/1528086", "_rev" : 1528086 }
    arango> v2 = db.vertex.save({ name : "vertex 2" });
    { "_id" : "86294/1593622", "_rev" : 1593622 }
    arango> e1 = db.relation.save(v1, v2, { label : "knows" });
    { "_id" : "1659158/3100950", "_rev" : 3100950 }
    arango> db._document(e1);
    { "_id" : "1659158/3100950", "_rev" : 3100950, "_from" : "86294/1528086", "_to" : "86294/1593622", "label" : "knows" }
 



<a name="1ShellEdgeEdges"></a>
    edge-collection  .edges(  vertex  )  

The   edges   operator finds all edges starting from (outbound) or ending in (inbound)   vertex  .

    edge-collection  .edges(  vertices  )  

The   edges   operator finds all edges starting from (outbound) or ending in (inbound) a document from   vertices  , which must a list of documents or document handles.



    arango> db.relation.edges("86294/1593622");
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
    edge-collection  .inEdges(  vertex  )  

The   edges   operator finds all edges ending in (inbound)   vertex  .

    edge-collection  .inEdges(  vertices  )  

The   edges   operator finds all edges ending in (inbound) a document from   vertices  , which must a list of documents or document handles.



    arango> db.relation.inEdges("86294/1528086");
    [ ]
    arango> db.relation.inEdges("86294/1593622");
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
    edge-collection  .outEdges(  vertex  )  

The   edges   operator finds all edges starting from (outbound)   vertices  .

    edge-collection  .outEdges(  vertices  )  

The   edges   operator finds all edges starting from (outbound) a document from   vertices  , which must a list of documents or document handles.



    arango> db.relation.outEdges("86294/1528086");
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
    arango> db.relation.outEdges("86294/1593622");
    [ ]
 

 


