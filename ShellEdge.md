# Handling Edges

This is an introduction to ArangoDB's interface for edges and how handle edges from the JavaScript shell <tt>arangosh</tt>. For other languages see the corresponding language API.

<ul><li><a href="ShellEdge">Handling Edges</a> <ul><li><a href="ShellEdge#wiki-1ShellEdgeIntro">Edges, Identifiers, Handles</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeShell">Working with Edges</a> <ul><li><a href="ShellEdge#wiki-1ShellEdgeCreate">edge-collection.save</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeEdges">edge-collection.edges</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeInEdges">edge-collection.inEdges</a> </li><li><a href="ShellEdge#wiki-1ShellEdgeOutEdges">edge-collection.outEdges</a> </li></ul>


  </li></ul>
</li></ul>


  

<a name="1ShellEdgeIntro"></a>

## Edges, Identifiers, Handles

 XMLMISSING Edge XMLMISSING : Edges in ArangoDB are special documents. In addition to the internal attributes <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_from</tt> and <tt>_to</tt>, which contain document handles, namely the start-point and the end-point of the edge. 



 XMLMISSING Edge Collection XMLMISSING : Edge collections are special collection where edge documents live. Instead of using <tt>db</tt>, one must use <tt>edges</tt> to access the edge collection. 



<a name="1ShellEdgeShell"></a>

## Working with Edges

<a name="1ShellEdgeCreate"></a>
 XMLMISSING  XMLMISSING edge-collection XMLMISSING .save( XMLMISSING from XMLMISSING ,  XMLMISSING to XMLMISSING ,  XMLMISSING document XMLMISSING ) XMLMISSING 

Saves a new edge and returns the document-handle.  XMLMISSING from XMLMISSING  and  XMLMISSING to XMLMISSING  must be documents or document references.

 XMLMISSING  XMLMISSING edge-collection XMLMISSING .save( XMLMISSING from XMLMISSING ,  XMLMISSING to XMLMISSING ,  XMLMISSING document XMLMISSING ,  XMLMISSING waitForSync XMLMISSING ) XMLMISSING 

The optional  XMLMISSING waitForSync XMLMISSING  parameter can be used to force synchronisation of the document creation operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.



    arango> v1 = db.vertex.save({ name : "vertex 1" });
    { "_id" : "86294/1528086", "_rev" : 1528086 }
    arango> v2 = db.vertex.save({ name : "vertex 2" });
    { "_id" : "86294/1593622", "_rev" : 1593622 }
    arango> e1 = db.relation.save(v1, v2, { label : "knows" });
    { "_id" : "1659158/3100950", "_rev" : 3100950 }
    arango> db._document(e1);
    { "_id" : "1659158/3100950", "_rev" : 3100950, "_from" : "86294/1528086", "_to" : "86294/1593622", "label" : "knows" }
 



<a name="1ShellEdgeEdges"></a>
 XMLMISSING  XMLMISSING edge-collection XMLMISSING .edges( XMLMISSING vertex XMLMISSING ) XMLMISSING 

The  XMLMISSING edges XMLMISSING  operator finds all edges starting from (outbound) or ending in (inbound)  XMLMISSING vertex XMLMISSING .

 XMLMISSING  XMLMISSING edge-collection XMLMISSING .edges( XMLMISSING vertices XMLMISSING ) XMLMISSING 

The  XMLMISSING edges XMLMISSING  operator finds all edges starting from (outbound) or ending in (inbound) a document from  XMLMISSING vertices XMLMISSING , which must a list of documents or document handles.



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
 XMLMISSING  XMLMISSING edge-collection XMLMISSING .inEdges( XMLMISSING vertex XMLMISSING ) XMLMISSING 

The  XMLMISSING edges XMLMISSING  operator finds all edges ending in (inbound)  XMLMISSING vertex XMLMISSING .

 XMLMISSING  XMLMISSING edge-collection XMLMISSING .inEdges( XMLMISSING vertices XMLMISSING ) XMLMISSING 

The  XMLMISSING edges XMLMISSING  operator finds all edges ending in (inbound) a document from  XMLMISSING vertices XMLMISSING , which must a list of documents or document handles.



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
 XMLMISSING  XMLMISSING edge-collection XMLMISSING .outEdges( XMLMISSING vertex XMLMISSING ) XMLMISSING 

The  XMLMISSING edges XMLMISSING  operator finds all edges starting from (outbound)  XMLMISSING vertices XMLMISSING .

 XMLMISSING  XMLMISSING edge-collection XMLMISSING .outEdges( XMLMISSING vertices XMLMISSING ) XMLMISSING 

The  XMLMISSING edges XMLMISSING  operator finds all edges starting from (outbound) a document from  XMLMISSING vertices XMLMISSING , which must a list of documents or document handles.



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
 

 


