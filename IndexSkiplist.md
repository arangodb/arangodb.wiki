# Skip-Lists

 <a href="IndexHash">prev</a> | <a href="DbaManual">home</a> | <a href="IndexBitArray">next</a> 
<ul><li><a href="IndexSkiplist">Skip-Lists</a>
<ul><li><a href="IndexSkiplist#wiki-1IndexSkiplistIntro">Introduction to Skiplist Indexes</a></li>
<li><a href="IndexSkiplist#wiki-1IndexSkiplistShell">Accessing Skip-List Indexes from the Shell</a>
<ul><li><a href="IndexSkiplist#wiki-1IndexSkiplistShellEnsureUniqueSkiplist">collection.ensureUniqueSkiplist</a></li>
<li><a href="IndexSkiplist#wiki-1IndexSkiplistShellEnsureSkiplist">collection.ensureSkiplist</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1IndexSkiplistIntro"></a>

## Introduction to Skiplist Indexes

This is an introduction to ArangoDB's skip-lists.

It is possible to define a skip-list index on one or more attributes (or paths) of a documents. This skip-list is then used in queries to locate documents within a given range. If the skip-list is unique, then no two documents are allowed to have the same set of attribute values.

<a name="1IndexSkiplistShell"></a>

## Accessing Skip-List Indexes from the Shell

<a name="1IndexSkiplistShellEnsureUniqueSkiplist"></a>
 <tt>ensureUniqueSkiplist(<tt>field1</tt>,  <tt>field2</tt>, ...,  <tt>fieldn</tt>) </tt>

Creates a skiplist index on all documents using attributes as paths to the fields. At least one attribute must be given. All documents, which do not have the attribute path or with ore or more values that are not suitable, are ignored.

In case that the index was successfully created, the index identifier is returned.



    arangod> db.ids.ensureUniqueSkiplist("myId");
    { "id" : "41236104/42612360", "unique" : true, "type" : "skiplist", "fields" : ["myId"], "isNewlyCreated" : true }
    
    arangod> db.ids.save({ "myId": 123 });
    { "_id" : "41236104/42743432", "_rev" : "42743432" }
    arangod> db.ids.save({ "myId": 456 });
    { "_id" : "41236104/42808968", "_rev" : "42808968" }
    arangod> db.ids.save({ "myId": 789 });
    { "_id" : "41236104/42874504", "_rev" : "42874504" } 
    
    arangod> db.ids.save({ "myId": 123 });
    JavaScript exception in file '(arango)' at 1,8: [ArangoError 1210: cannot save document: unique constraint violated]
    !db.ids.save({ "myId": 123 });
    !       ^
    stacktrace: [ArangoError 1210: cannot save document: unique constraint violated]
        at (arango):1:8
    
    
    arangod> db.ids.ensureUniqueSkiplist("name.first", "name.last");
    { "id" : "41236104/43362549", "unique" : true, "type" : "skiplist", "fields" : ["name.first", "name.last"], "isNewlyCreated" : true }
    
    arangod> db.ids.save({ "name" : { "first" : "hans", "last": "hansen" }});
    { "_id" : "41236104/43755765", "_rev" : "43755765", "_key" : "43755765" }
    arangod> db.ids.save({ "name" : { "first" : "jens", "last": "jensen" }});
    { "_id" : "41236104/43821301", "_rev" : "43821301", "_key" : "43821301" }
    arangod> db.ids.save({ "name" : { "first" : "hans", "last": "jensen" }});
    { "_id" : "41236104/43886837", "_rev" : "43886837", "_key" : "43886837" }
    
    arangod> db.ids.save({ "name" : { "first" : "hans", "last": "hansen" }});
    JavaScript exception in file '(arango)' at 1,8: [ArangoError 1210: cannot save document: unique constraint violated]
    !db.ids.save({"name" : {"first" : "hans", "last": "hansen" }});
    !       ^
    stacktrace: [ArangoError 1210: cannot save document: unique constraint violated]
        at (arango):1:8
 



<a name="1IndexSkiplistShellEnsureSkiplist"></a>
 <tt>ensureSkiplist(<tt>field1</tt>,  <tt>field2</tt>, ...,  <tt>fieldn</tt>) </tt>

Creates a multi skiplist index on all documents using attributes as paths to the fields. At least one attribute must be given. All documents, which do not have the attribute path or with ore or more values that are not suitable, are ignored.

In case that the index was successfully created, the index identifier is returned.



    arangod> db.names.ensureSkiplist("first");
    { "id" : "41349252/42725508", "unique" : false, "type" : "skiplist", "fields" : ["first"], "isNewlyCreated" : true }
    
    arangod> db.names.save({ "first" : "Tim" });
    { "_id" : "41349252/42856580", "_rev" : "42856580" }
    arangod> db.names.save({ "first" : "Tom" });
    { "_id" : "41349252/42922116", "_rev" : "42922116" }
    arangod> db.names.save({ "first" : "John" });
    { "_id" : "41349252/42987652", "_rev" : "42987652" }
    arangod> db.names.save({ "first" : "Tim" });
    { "_id" : "41349252/43053188", "_rev" : "43053188" }
    arangod> db.names.save({ "first" : "Tom" });
    { "_id" : "41349252/43118724", "_rev" : "43118724" }
 

 


