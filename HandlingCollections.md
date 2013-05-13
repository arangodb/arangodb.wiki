# Handling Collections

 <a href="UserManualWebInterface">prev</a> | <a href="UserManual">home</a> | <a href="HandlingDocuments">next</a> 
<ul><li><a href="HandlingCollections">Handling Collections</a>
<ul><li><a href="HandlingCollections#wiki-1HandlingCollectionsIntro">JavaScript Interface to Collections </a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsResource">Address of a Collection </a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsShell">Working with Collections </a>
<ul><li><a href="HandlingCollections#wiki-1HandlingCollectionsCollectionMethods">Collection Methods </a>
<ul><li><a href="HandlingCollections#wiki-1HandlingCollectionsDrop">collection.drop</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsFigures">collection.figures</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsProperties">collection.properties</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsRevision">collection.revision</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsLoad">collection.load</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsUnload">collection.unload</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsUnload">collection.rename</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsTruncate">collection.truncate</a></li>
</ul>
</li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsDatabaseMethods">Database Methods </a>
<ul><li><a href="HandlingCollections#wiki-1HandlingCollectionsRead">db._collection</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsReadAll">db._collections</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsReadShortCut">db.collection-name</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsCreate">db._create</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsDropDb">db._drop</a></li>
<li><a href="HandlingCollections#wiki-1HandlingCollectionsTruncateDb">db._truncate</a> </li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HandlingCollectionsIntro"></a>

## JavaScript Interface to Collections 

This is an introduction to ArangoDB's interface for collections and how handle collections from the JavaScript shell <em>arangosh</em>. For other languages see the corresponding language API.

The most import call is the call to create a new collection, see <a href="HandlingCollections#wiki-1HandlingCollectionsCreate">_create</a>.

 <tt>Collection</tt>: A collection consists of documents. It is uniquely identified by the server via its collection identifier. It also has a unique name that clients should use to identify and access it. Collections have a type that is specified by the user when the collection is created. There currently are <em>document</em> and <em>edge</em> collections. The default type is <em>document</em>. 



 <tt>Collection Identifier</tt>: A collection identifier identifies a collection in a database. It is a string value and is unique within the database. Up to including ArangoDB 1.1, the collection identifier has been a client's primary means to access collections. Starting with ArangoDB 1.2, clients should instead use a collection's unique name to access a collection instead of its identifier.

ArangoDB currently uses 64bit unsigned integer values to maintain collection ids internally. When returning collection ids to clients, ArangoDB will put them into a string to ensure the collection id is not clipped by clients that do not support big integers. Clients should treat the collection ids returned by ArangoDB as opaque strings when they store or use it locally.

Note: collection ids have been returned as integers up to including ArangoDB 1.1 



 <tt>Collection Name</tt>: A collection name identifies a collection in a database. It is a string and is unique within the database. Unlike the collection identifier it is supplied by the creator of the collection. The collection name must consist of letters, digits and the characters <tt>_</tt> (underscore), <tt>-</tt> (dash), and <tt>:</tt> (colon). Please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a> for more information on valid collection names. 



<a name="1HandlingCollectionsResource"></a>

## Address of a Collection 

All collections in ArangoDB have an unique identifier and a unique name. ArangoDB internally uses the collection's unique identifier to look up collections. This identifier however is managed by ArangoDB and the user has no control over it. In order to allow users use their own names, each collection also has a unique name, which is specified by the user. To access a collection from the user perspective, the collection name should be used, i.e.:

db._collection( <tt>collection-name</tt>)

A collection is created by a  <tt>db._create</tt> call, see <a href="HandlingCollections#wiki-1HandlingCollectionsCreate">_create</a>.

For example: Assume that the collection identifier is <tt>7254820</tt> and the name is <tt>demo</tt>, then the collection can be accessed as: 

    db._collection("demo")


If no collection with such a name exists, then <tt>null</tt> is returned.

There is a short-cut that can be used for non-system collections:

db. <tt>collection-name</tt>

This call will either return the collection named  <tt>collection-name</tt> or create a new one with that name and a set of default properties.

Note: creating a collection on the fly using <tt>db. <tt>collection-name</tt></tt> does not work in arangosh. To create a new collection from arangosh, please use

db._create( <tt>collection-name</tt>)

<a name="1HandlingCollectionsShell"></a>

## Working with Collections 

<a name="1HandlingCollectionsCollectionMethods"></a>

### Collection Methods 

<a name="1HandlingCollectionsDrop"></a>
 <tt> <tt>collection</tt>.drop() </tt>

Drops a  <tt>collection</tt> and all its indexes.



Drops a collection:



    arango> col = db.examples;
    [ArangoCollection 109757, "examples" (status unloaded)]
    arango> col.drop()
    arango> col;
    [ArangoCollection 109757, "examples" (status deleted)]
 



<a name="1HandlingCollectionsTruncate"></a>
 <tt> <tt>collection</tt>.truncate() </tt>

Truncates a  <tt>collection</tt>, removing all documents but keeping all its indexes.



Truncates a collection:

<pre>arango&gt; col = db.examples;
[ArangoCollection 91022, "examples" (status new born)]
arango&gt; col.save({ "Hallo" : "World" });
{ "_id" : "91022/1532814", "_rev" : 1532814 }
arango&gt; col.count();
1
arango&gt; col.truncate();
arango&gt; col.count();
0
</pre> 



<a name="1HandlingCollectionsProperties"></a>
 <tt> <tt>collection</tt>.properties() </tt>

Returns an object containing all collection properties.


<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li>
</ul>



<ul><li><tt>journalSize</tt> : The size of the journal in bytes.</li>
</ul>



<ul><li><tt>isVolatile</tt>: If <tt>true</tt> then the collection data will be kept in memory only and ArangoDB will not write or sync the data to disk.</li>
</ul>



<ul><li><tt>keyOptions</tt> (optional) additional options for key generation. This is a JSON array containing the following attributes (note: some of the attributes are optional):
<ul><li><tt>type</tt>: the type of the key generator used for the collection.</li>
<li><tt>allowUserKeys</tt>: if set to <tt>true</tt>, then it is allowed to supply own key values in the <tt>_key</tt> attribute of a document. If set to <tt>false</tt>, then the key generator will solely be responsible for generating keys and supplying own key values in the <tt>_key</tt> attribute of documents is considered an error.</li>
<li><tt>increment</tt>: increment value for <tt>autoincrement</tt> key generator. Not used for other key generator types.</li>
<li><tt>offset</tt>: initial offset value for <tt>autoincrement</tt> key generator. Not used for other key generator types.</li>
</ul>
</li>
</ul>


 <tt> <tt>collection</tt>.properties( <tt>properties</tt>) </tt>

Changes the collection properties.  <tt>properties</tt> must be a object with one or more of the following attribute(s):


<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li>
</ul>



<ul><li><tt>journalSize</tt> : The size of the journal in bytes.</li>
</ul>


Note that it is not possible to change the journal size after the journal or datafile has been created. Changing this parameter will only effect newly created journals. Also note that you cannot lower the journal size to less then size of the largest document already stored in the collection.

Note: some other collection properties, such as <tt>type</tt>, <tt>isVolatile</tt>, or <tt>keyOptions</tt> cannot be changed once the collection is created.



Read all properties



    arango> db.examples.properties()
    { "waitForSync" : false, "journalSize" : 33554432, "isVolatile" : false }


Change a property



    arango> db.examples.properties({ waitForSync : false })
    { "waitForSync" : false, "journalSize" : 33554432, "isVolatile" : false }
 



<a name="1HandlingCollectionsFigures"></a>
 <tt> <tt>collection</tt>.figures() </tt>

Returns an object containing all collection figures.


<ul><li><tt>alive.count</tt>: The number of living documents.</li>
<li><tt>alive.size</tt>: The total size in bytes used by all living documents.</li>
<li><tt>dead.count</tt>: The number of dead documents.</li>
<li><tt>dead.size</tt>: The total size in bytes used by all dead documents.</li>
<li><tt>dead.deletion</tt>: The total number of deletion markers.</li>
<li><tt>datafiles.count</tt>: The number of active datafiles.</li>
<li><tt>datafiles.fileSize</tt>: The total filesize of the active datafiles.</li>
<li><tt>journals.count</tt>: The number of journal files.</li>
<li><tt>journals.fileSize</tt>: The total filesize of the journal files.</li>
<li><tt>shapes.count</tt>: The total number of shapes used in the collection (this includes shapes that are not in use anymore)</li>
</ul>






    arango> db.demo.figures()
    { "alive" : { "count" : 1000, "size" : 45000 }, "dead" : { "count" : 0, "size" : 0, "deletion" : 0 }, "datafiles" : { "count" : 0, "fileSize" : 0 }, "journals" : { "count" : 1, "fileSize" : 33554432 }, "shapes" : { "count" : 7 } }
    
 



<a name="1HandlingCollectionsLoad"></a>
 <tt> <tt>collection</tt>.load() </tt>

Loads a collection into memory.





    arango> col = db.example;
    [ArangoCollection 164208316, "example" (status unloading)]
    arango> col.load();
    arango> col;
    [ArangoCollection 164208316, "example" (status loaded)]
 



<a name="1HandlingCollectionsRevision"></a>
 <tt> <tt>collection</tt>.revision() </tt>

Returns the revision id of the collection

The revision id is updated when the document data is modified, either by inserting, deleting, updating or replacing documents in it.

The revision id of a collection can be used by clients to check whether data in a collection has changed or if it is still unmodified since a previous fetch of the revision id.

The revision id returned is a string value. Clients should treat this value as an opaque string, and only use it for equality/non-equality comparisons. 



<a name="1HandlingCollectionsUnload"></a>
 <tt> <tt>collection</tt>.unload() </tt>

Starts unloading a collection from memory. Note that unloading is deferred until all query have finished.





    arango> col = db.example;
    [ArangoCollection 164208316, "example" (status loaded)]
    arango> col.unload();
    arango> col;
    [ArangoCollection 164208316, "example" (status unloaded)]
 



<a name="1HandlingCollectionsRename"></a>
 <tt> <tt>collection</tt>.rename( <tt>new-name</tt>) </tt>

Renames a collection using the  <tt>new-name</tt>. The  <tt>new-name</tt> must not already be used for a different collection.  <tt>new-name</tt> must also be a valid collection name. For more information on valid collection names please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a>.

If renaming fails for any reason, an error is thrown.





    arango> c = db.example;
    [ArangoCollection 68519, "example" (status new born)]
    arango> c.rename("better-example");
    arango> c;
    [ArangoCollection 68519, "better-example" (status new born)]
 



<a name="1HandlingCollectionsDatabaseMethods"></a>

### Database Methods 

<a name="1HandlingCollectionsRead"></a>
 <tt>db._collection(<tt>collection-name</tt>) </tt>

Returns the collection with the given name or null if no such collection exists.

 <tt>db._collection(<tt>collection-identifier</tt>) </tt>

Returns the collection with the given identifier or null if no such collection exists. Accessing collections by identifier is discouraged for end users. End users should access collections using the collection name.



Get a collection by name:



    arango> db._collection("demo");
    [ArangoCollection 145387, "demo" (status loaded)]


Get a collection by id:



    arango> db._collection(145387);
    [ArangoCollection 145387, "demo" (status loaded)]


Unknown collection:



    arango> db._collection("unknown")
    null
 



<a name="1HandlingCollectionsCreate"></a>
 <tt>db._create(<tt>collection-name</tt>) </tt>

Creates a new collection named  <tt>collection-name</tt>. If the collection name already exists or if the name format is invalid, an error is thrown. For more information on valid collection names please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a>.

The type of the collection is automatically determined by the object that  <tt>_create</tt> is invoked with:
<ul><li>if invoked on <tt>db</tt>, a document collection will be created</li>
<li>if invoked on <tt>edges</tt>, an edge collection will be created</li>
</ul>


 <tt>db._create(<tt>collection-name</tt>,  <tt>properties</tt>) </tt>

 <tt>properties</tt> must be an object with the following attributes:


<ul><li><tt>waitForSync</tt> (optional, default <tt>false</tt>): If <tt>true</tt> creating a document will only return after the data was synced to disk.</li>
</ul>



<ul><li><tt>journalSize</tt> (optional, default is a <a href="CommandLine#wiki-1CommandLineArangod">configuration parameter</a>): The maximal size of a journal or datafile. Note that this also limits the maximal size of a single object. Must be at least 1MB.</li>
</ul>



<ul><li><tt>isSystem</tt> (optional, default is <tt>false</tt>): If <tt>true</tt>, create a system collection. In this case  <tt>collection-name</tt> should start with an underscore. End users should normally create non-system collections only. API implementors may be required to create system collections in very special occasions, but normally a regular collection will do.</li>
</ul>



<ul><li><tt>isVolatile</tt> (optional, default is <tt>false</tt>): If <tt>true</tt> then the collection data is kept in-memory only and not made persistent. Unloading the collection will cause the collection data to be discarded. Stopping or re-starting the server will also cause full loss of data in the collection. Setting this option will make the resulting collection be slightly faster than regular collections because ArangoDB does not enforce any synchronisation to disk and does not calculate any CRC checksums for datafiles (as there are no datafiles).</li>
</ul>



<ul><li><tt>keyOptions</tt> (optional) additional options for key generation. If specified, then <tt>keyOptions</tt> should be a JSON array containing the following attributes (note: some of them are optional):
<ul><li><tt>type</tt>: specifies the type of the key generator. The currently available generators are <tt>traditional</tt> and <tt>autoincrement</tt>.</li>
<li><tt>allowUserKeys</tt>: if set to <tt>true</tt>, then it is allowed to supply own key values in the <tt>_key</tt> attribute of a document. If set to <tt>false</tt>, then the key generator will solely be responsible for generating keys and supplying own key values in the <tt>_key</tt> attribute of documents is considered an error.</li>
<li><tt>increment</tt>: increment value for <tt>autoincrement</tt> key generator. Not used for other key generator types.</li>
<li><tt>offset</tt>: initial offset value for <tt>autoincrement</tt> key generator. Not used for other key generator types.</li>
</ul>
</li>
</ul>




With defaults:



    arango> c = db._create("cars");
    [ArangoCollection 111137, "cars" (status loaded)]
    arango> c.properties()
    { "waitForSync" : false, "journalSize" : 33554432, "isVolatile" : false }


With properties:



    arango> c = db._create("cars", { waitForSync : true, journalSize : 1024 * 1204 });
    [ArangoCollection 96384, "cars" (status loaded)]
    arango> c.properties()
    { "waitForSync" : true, "journalSize" : 1232896, "isVolatile" : false }


With a key generator:



    arango> db._create("users", { keyOptions: { type: "autoincrement", offset: 10, increment: 5 } });
    [ArangoCollection 1533103587969, "users" (type document, status loaded)]
    
    arango> db.users.save({ name: "user 1" });
    { "_id" : "users/10", "_rev" : "1533104964225", "_key" : "10" }
    arango> db.users.save({ name: "user 2" });
    { "_id" : "users/15", "_rev" : "1533105095297", "_key" : "15" }
    arango> db.users.save({ name: "user 3" });
    { "_id" : "users/20", "_rev" : "1533105226369", "_key" : "20" }


With a special key option:



    arangod> db._create("users", { keyOptions: { allowUserKeys: false } });
    [ArangoCollection 1533105490832, "users" (type document, status loaded)]
    
    arangod> db.users.save({ name: "user 1" });
    { "_id" : "users/1533106867088", "_rev" : "1533106867088", "_key" : "1533106867088" }
    
    arangod> db.users.save({ name: "user 2", _key: "myuser" });
    JavaScript exception in file '(arango)' at 1,10: [ArangoError 1222: cannot save document: unexpected document key]
    !db.users.save({ name: "user 2", _key: "myuser" });
    !         ^
    stacktrace: Error: cannot save document: unexpected document key
        at (arango):1:10
 



<a name="1HandlingCollectionsReadAll"></a>
 <tt>db._collections()</tt>

Returns all collections of the given database.





    arango> db.examples.load();
    arango> var d = db.demo;
    arango> db._collections();
    [[ArangoCollection 96393, "examples" (status loaded)], [ArangoCollection 1407113, "demo" (status new born)]]
 



<a name="1HandlingCollectionsReadShortCut"></a>
 <tt>db.<tt>collection-name</tt> </tt>

Returns the collection with the given  <tt>collection-name</tt>. If no such collection exists, create a collection named  <tt>collection-name</tt> with the default properties.





    arango> db.examples;
    [ArangoCollection 110371, "examples" (status new born)]
 



<a name="1HandlingCollectionsDropDb"></a>
 <tt>db._drop(<tt>collection</tt>) </tt>

Drops a  <tt>collection</tt> and all its indexes.

 <tt>db._drop(<tt>collection-identifier</tt>) </tt>

Drops a collection identified by  <tt>collection-identifier</tt> and all its indexes. No error is thrown if there is no such collection.

 <tt>db._drop(<tt>collection-name</tt>) </tt>

Drops a collection named  <tt>collection-name</tt> and all its indexes. No error is thrown if there is no such collection.



Drops a collection:



    arango> col = db.examples;
    [ArangoCollection 109757, "examples" (status unloaded)]
    arango> db._drop(col)
    arango> col;
    [ArangoCollection 109757, "examples" (status deleted)]


Drops a collection identified by name:



    arango> col = db.examples;
    [ArangoCollection 85198, "examples" (status new born)]
    arango> db._drop("examples");
    arango> col;
    [ArangoCollection 85198, "examples" (status deleted)]
 



<a name="1HandlingCollectionsTruncateDb"></a>
 <tt>db._truncate(<tt>collection</tt>) </tt>

Truncates a  <tt>collection</tt>, removing all documents but keeping all its indexes.

 <tt>db._truncate(<tt>collection-identifier</tt>) </tt>

Truncates a collection identified by  <tt>collection-identified</tt>. No error is thrown if there is no such collection.

 <tt>db._truncate(<tt>collection-name</tt>) </tt>

Truncates a collection named  <tt>collection-name</tt>. No error is thrown if there is no such collection.



Truncates a collection:



    arango> col = db.examples;
    [ArangoCollection 91022, "examples" (status new born)]
    arango> col.save({ "Hello" : "World" });
    { "_id" : "91022/1532814", "_rev" : "1532814" }
    arango> col.count();
    1
    arango> db._truncate(col);
    arango> col.count();
    0


Truncates a collection identified by name:



    arango> col = db.examples;
    [ArangoCollection 91022, "examples" (status new born)]
    arango> col.save({ "Hello" : "World" });
    { "_id" : "91022/1532814", "_rev" : "1532814" }
    arango> col.count();
    1
    arango> db._truncate("examples");
    arango> col.count();
    0
 

 


