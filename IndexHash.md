# Hash Indexes

This is an introduction to AvocadoDB's hash indexes.

<hr>

 <ol><li><a href="IndexHash#wiki-1IndexHashHttp">Accessing Hash Indexes via Http</a> <ol><li><a href="IndexHash#wiki-1IndexHashHttpEnsureUniqueConstraint">POST /_api/index</a> </li></ol>
</li><li><a href="IndexHash#wiki-1IndexHashShell">Accessing hash Indexes from the Shell</a> <ol><li><a href="IndexHash#wiki-1IndexHashShellEnsureUniqueConstraint">collection.ensureUniqueConstraint</a> </li><li><a href="IndexHash#wiki-1IndexHashShellEnsureHashIndex">collection.ensureHashIndex</a> </li></ol>
</li></ol>



 <hr>



It is possible to define a hash index on one or more attributes (or paths) of a documents. This hash is then used in queries to locate documents in O(1) operations. If the hash is unique, then no two documents are allowed to have the same set of attribute values.

<a name="1IndexHashHttp"></a>

## Accessing Hash Indexes via Http

<a name="1IndexHashHttpEnsureUniqueConstraint"></a>
<b>POST /_api/index?collection=<em>collection-identifier</em></b>

Creates a hash index for the collection <em>collection-identifier</em>, if it does not already exist. The call expects an object containing the index details.

<ul><li><tt>type</tt>: must be equal to <tt>"hash"</tt>.</li></ul>


<ul><li><tt>fields</tt>: A list of attribute paths.</li></ul>


<ul><li><tt>unique</tt>: If <tt>true</tt>, then create a unique index.</li></ul>


If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.

If the collection already contains documents and you try to create a unique hash index in such a way that there are documents violating the uniqueness, then a <tt>HTTP 400</tt> is returned.

<b>Examples</b>



Creating an unique constraint:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/102901008
    { "type" : "hash", "unique" : true, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "167137465/168054969",
      "type": "hash",
      "isNewlyCreated": true,
      "unique": true,
      "error": false
    }


Creating a hash index:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/105981200
    { "type" : "hash", "unique" : false, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "169693369/171069625",
      "type": "hash",
      "isNewlyCreated": true,
      "unique": false,
      "error": false
    }
 




<a name="1IndexHashShell"></a>

## Accessing hash Indexes from the Shell

<a name="1IndexHashShellEnsureUniqueConstraint"></a>
<b>ensureUniqueConstraint(<em>field1</em>, <em>field2</em>, ..., <em>fieldn</em>)</b>

Creates a unique hash index on all documents using <em>field1</em>, <em>field2</em>, ... as attribute paths. At least one attribute path must be given.

When a unique constraint is in effect for a collection, then all documents which contain the given attributes must differ in the attribute values. Creating a new document or updating a document will fail, if the uniqueness is violated. If any attribute value is null for a document, this document is ignored by the index.

Note that non-existing attribute paths in a document are treat as if the value were <tt>null</tt>.

In case that the index was successfully created, the index identifier is returned.

<b>Examples</b>



    avocado> db.four.ensureUniqueConstraint("a", "b.c");
    { "id" : "164405/1147445", "unique" : true, "type" : "hash", "fields" : ["a", "b.c"], "isNewlyCreated" : true }
    
    avocado> db.four.save({ a : 1, b : { c : 1 } });
    { "_id" : "164405/1868341", "_rev" : 1868341 }
    
    avocado> db.four.save({ a : 1, b : { c : 1 } });
    JavaScript exception in file \'(avocado)\' at 1,9: [AvocadoError 1210: cannot save document]
    !db.four.save({ a : 1, b : { c : 1 } });
    !        ^
    stacktrace: [AvocadoError 1210: cannot save document]
        at (avocado):1:9
    
    avocado> db.four.save({ a : 1, b : { c : null } });
    { "_id" : "164405/2196021", "_rev" : 2196021 }
    
    avocado> db.four.save({ a : 1 });
    { "_id" : "164405/2196023", "_rev" : 2196023 }
 


 <hr>



<a name="1IndexHashShellEnsureHashIndex"></a>
<b>ensureHashIndex(<em>field1</em>, <em>field2</em>, ..., <em>fieldn</em>)</b>

Creates a unique hash index on all documents using <em>field1</em>, <em>field2</em>, ... as attribute paths. At least one attribute path must be given.

Note that non-existing attribute paths in a document are treat as if the value were <tt>null</tt>.

In case that the index was successfully created, the index identifier is returned.

<b>Examples</b>



    avocado> db.test.ensureHashIndex("a");
    { "id" : "4873815/5922391", "unique" : false, "type" : "hash", "fields" : ["a"], "isNewlyCreated" : true }
    
    avocado> db.test.save({ a : 1 });
    { "_id" : "4873815/6381143", "_rev" : 6381143 }
    
    avocado> db.test.save({ a : 1 });
    { "_id" : "4873815/6446679", "_rev" : 6446679 }
    
    avocado> db.test.save({ a : null });
    { "_id" : "4873815/6708823", "_rev" : 6708823 }
 


 


