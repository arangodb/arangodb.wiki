# Cap Constraint

 <a href="HandlingIndexes">prev</a> | <a href="DbaManual">home</a> | <a href="IndexGeo">next</a> 
<ul><li><a href="IndexCap">Cap Constraint</a>
<ul><li><a href="IndexCap#wiki-1IndexCapIntro">Introduction to Cap Constraints</a></li>
<li><a href="IndexCap#wiki-1IndexCapShell">Accessing Cap Constraints from the Shell</a>
<ul><li><a href="IndexCap#wiki-1IndexCapShellEnsureCapConstraint">collection.ensureCapConstraint</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1IndexCapIntro"></a>

## Introduction to Cap Constraints

This is an introduction to ArangoDB's size restrictions aka cap constraints for collections.

It is possible to restrict the size of collections. If you add a document and the size exceeds the limit, then the least recently created or updated document will be dropped. The size of a collection is measured in the number of (non-deleted) documents a collection contains. Using a cap constraint, a collection can be used as a FIFO container, with just the newest documents remaining in the collection.

For example, this might be to keep a list of just the most recent log entries.

<a name="1IndexCapShell"></a>

## Accessing Cap Constraints from the Shell

<a name="1IndexCapShellEnsureCapConstraint"></a>
 <tt> <tt>collection</tt>.ensureCapConstraint( <tt>size</tt>) </tt>

Creates a size restriction aka cap for the collection of  <tt>size</tt>. If the restriction is in place and the ( <tt>size</tt> plus one) document is added to the collection, then the least recently created or updated document is removed.

Note that at most one cap constraint is allowed per collection.

Note that the collection should be empty. Otherwise the behavior is undefined, i. e., it is undefined which documents will be removed first.

Note that this does not imply any restriction of the number of revisions of documents.



Restrict the number of document to at most 10 documents:



    arango> db.examples.ensureCapConstraint(10);
    { "id" : "147879/934311", "type" : "cap", "size" : 10, "isNewlyCreated" : true }
    
    arango> for (var i = 0;  i < 20;  ++i) { var d = db.examples.save( { n : i } ); }
    
    arango> db.examples.count();
    10
 

 


