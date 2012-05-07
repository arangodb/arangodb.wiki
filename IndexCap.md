# Cap Constraint

This is an introduction to AvocadoDB's size restrictions aka cap for collections.

<hr>

 <ol><li><a href="IndexCap#wiki-1IndexCapHttp">Accessing Cap Constraints via Http</a> <ol><li><a href="IndexCap#wiki-1IndexCapHttpEnsureCapConstraint">POST /_api/index</a> </li></ol>
</li><li><a href="IndexCap#wiki-1IndexCapShell">Accessing Cap Constraints from the Shell</a> <ol><li><a href="IndexCap#wiki-1IndexCapShellEnsureCapConstraint">collection.ensureCapConstraint</a> </li></ol>
</li></ol>



 <hr>



It is possible to restrict the size of collection. If you add a document and the size exceeds the limit, then the least recently created or updated document will be dropped.

<a name="1IndexCapHttp"></a>

## Accessing Cap Constraints via Http

<a name="1IndexCapHttpEnsureCapConstraint"></a>
<b>POST /_api/index?collection=<em>collection-identifier</em></b>

Creates a cap constraint for the collection <em>collection-identifier</em>, if it does not already exist. Expects an object containing the index details.

<ul><li><tt>type</tt>: must be equal to <tt>"cap"</tt>.</li></ul>


<ul><li><tt>size</tt>: The maximal size of documents.</li></ul>


If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.

<b>Examples</b>



Creating a cap collection

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=1786279
    { "type" : "cap", "size" : 10 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "size": 10,
      "code": 201,
      "id": "1786279/2769319",
      "type": "cap",
      "isNewlyCreated": true,
      "error": false
    }
 




<a name="1IndexCapShell"></a>

## Accessing Cap Constraints from the Shell

<a name="1IndexCapShellEnsureCapConstraint"></a>
<b><em>collection</em>.ensureCapConstraint(<em>size</em>)</b>

Creates a size restriction aka cap for the collection of <em>size</em>. If the restriction is in place and the (<em>size</em> plus one) document is added to the collection, then the least recently created or updated document is removed.

Note that at most one cap constraint is allowed per collection.

Note that the collection should be empty. Otherwise the behavior is undefined, i. e., it is undefined which documents will be removed first.

Note that this does not imply any restriction of the number of revisions of documents.

<b>Examples</b>



Restrict the number of document to at most 10 documents:

    avocado> db.examples.ensureCapConstraint(10);
    { "id" : "147879/934311", "type" : "cap", "size" : 10, "isNewlyCreated" : true }
    
    avocado> for (var i = 0;  i < 20;  ++i) { var d = db.examples.save( { n : i } ); }
    
    avocado> db.examples.count();
    10
 


 


