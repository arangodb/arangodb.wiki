# Handling Edges

 <a href="HandlingDocuments">prev</a> | <a href="UserManual">home</a> | <a href="SimpleQueries">next</a> 
<ul><li><a href="HandlingEdges">Handling Edges</a>
<ul><li><a href="HandlingEdges#wiki-1HandlingEdgesIntro">Edges, Identifiers, Handles </a></li>
<li><a href="HandlingEdges#wiki-1HandlingEdgesShell">Working with Edges </a>
<ul><li><a href="HandlingEdges#wiki-1HandlingEdgesCreate">edge-collection.save</a></li>
<li><a href="HandlingEdges#wiki-1HandlingEdgesEdges">edge-collection.edges</a></li>
<li><a href="HandlingEdges#wiki-1HandlingEdgesInEdges">edge-collection.inEdges</a></li>
<li><a href="HandlingEdges#wiki-1HandlingEdgesOutEdges">edge-collection.outEdges</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HandlingEdgesIntro"></a>

## Edges, Identifiers, Handles 

This is an introduction to ArangoDB's interface for edges and how handle edges from the JavaScript shell <tt>arangosh</tt>. For other languages see the corresponding language API.

 <tt>Edge</tt>: Edges in ArangoDB are special documents. In addition to the internal attributes <tt>_key</tt>, <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_from</tt> and <tt>_to</tt>, which contain document handles, namely the start-point and the end-point of the edge.

<tt>_from</tt> and <tt>_to</tt> contain document handles, e.g.: 

    { "_from" : "myvertices/doc1", "_to" : "myvertices/doc2", ... } 


The values of <tt>_from</tt> and <tt>_to</tt> are immutable once saved. 



 <tt>Edge Collection</tt>: Edge collections are special collection that store edge documents. Edge documents are connection documents that reference other documents. The type of a collection must be specified when a collection is created and cannot be changed afterwards. 



<a name="1HandlingEdgesShell"></a>

## Working with Edges 

<a name="1HandlingEdgesCreate"></a>
 <tt> <tt>edge-collection</tt>.save( <tt>from</tt>,  <tt>to</tt>,  <tt>document</tt>) </tt>

Saves a new edge and returns the document-handle.  <tt>from</tt> and  <tt>to</tt> must be documents or document references.

 <tt> <tt>edge-collection</tt>.save( <tt>from</tt>,  <tt>to</tt>,  <tt>document</tt>,  <tt>waitForSync</tt>) </tt>

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document creation operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.





    arango> v1 = db.vertex.save({ name : "vertex 1" });
    { "_id" : "86294/1528086", "_rev" : "1528086" }
    arango> v2 = db.vertex.save({ name : "vertex 2" });
    { "_id" : "86294/1593622", "_rev" : "1593622" }
    arango> e1 = db.relation.save(v1, v2, { label : "knows" });
    { "_id" : "1659158/3100950", "_rev" : "3100950" }
    arango> db._document(e1);
    { "_id" : "1659158/3100950", "_rev" : "3100950", "_from" : "86294/1528086", "_to" : "86294/1593622", "label" : "knows" }
 



<a name="1HandlingEdgesEdges"></a>
 <tt> <tt>edge-collection</tt>.edges( <tt>vertex</tt>) </tt>

The  <tt>edges</tt> operator finds all edges starting from (outbound) or ending in (inbound)  <tt>vertex</tt>.

 <tt> <tt>edge-collection</tt>.edges( <tt>vertices</tt>) </tt>

The  <tt>edges</tt> operator finds all edges starting from (outbound) or ending in (inbound) a document from  <tt>vertices</tt>, which must a list of documents or document handles.





    arango> db.relation.edges("86294/1593622");
    [
      {
        "_id" : "1659158/3100950", 
        "_rev" : "3100950", 
        "_from" : "86294/1528086",
        "_to" : "86294/1593622", 
        "label" : "knows"
      }
    ]
 



<a name="1HandlingEdgesInEdges"></a>
 <tt> <tt>edge-collection</tt>.inEdges( <tt>vertex</tt>) </tt>

The  <tt>edges</tt> operator finds all edges ending in (inbound)  <tt>vertex</tt>.

 <tt> <tt>edge-collection</tt>.inEdges( <tt>vertices</tt>) </tt>

The  <tt>edges</tt> operator finds all edges ending in (inbound) a document from  <tt>vertices</tt>, which must a list of documents or document handles.





    arango> db.relation.inEdges("86294/1528086");
    [ ]
    arango> db.relation.inEdges("86294/1593622");
    [
      {
        "_id" : "1659158/3100950",
        "_rev" : "3100950", 
        "_from" : "86294/1528086",
        "_to" : "86294/1593622",
        "label" :
        "knows"
      }
    ]
 



<a name="1HandlingEdgesOutEdges"></a>
 <tt> <tt>edge-collection</tt>.outEdges( <tt>vertex</tt>) </tt>

The  <tt>edges</tt> operator finds all edges starting from (outbound)  <tt>vertices</tt>.

 <tt> <tt>edge-collection</tt>.outEdges( <tt>vertices</tt>) </tt>

The  <tt>edges</tt> operator finds all edges starting from (outbound) a document from  <tt>vertices</tt>, which must a list of documents or document handles.





    arango> db.relation.outEdges("86294/1528086");
    [
      {
        "_id" : "1659158/3100950",
        "_rev" : "3100950",
        "_from" : "86294/1528086",
        "_to" : "86294/1593622",
        "label" :
        "knows"
      }
    ]
    arango> db.relation.outEdges("86294/1593622");
    [ ]
 

 


