# Handling Collections



This is an introduction to ArangoDB's interface for collections and how handle collections from the JavaScript shell <tt>arangosh</tt>. For other languages see the corresponding language API.

The most import call is the call to create a new collection, see <a href="ShellCollection#wiki-1ShellCollectionCreate">_create</a>.

<ul><li><a href="ShellCollection">Handling Collections</a> <ul><li><a href="ShellCollection#wiki-1ShellCollectionIntro">Collections</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionResource">Address of a Collection</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionShell">Working with Collections</a> <ul><li><a href="ShellCollection#wiki-1ShellCollectionCollectionMethods">Collection Methods</a> <ul><li><a href="ShellCollection#wiki-1ShellCollectionDrop">collection.drop</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionTruncate">collection.truncate</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionProperties">collection.properties</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionFigures">collection.figures</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionLoad">collection.load</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionUnload">collection.unload</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionUnload">collection.rename</a> </li></ul>
</li><li><a href="ShellCollection#wiki-1ShellCollectionDatabaseMethods">Database Methods</a> <ul><li><a href="ShellCollection#wiki-1ShellCollectionRead">db._collection</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionCreate">db._create</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionReadAll">db._collections</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionReadShortCut">db.collection-name</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionDropDb">db._drop</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionTruncateDb">db._truncate</a> </li></ul>
</li></ul>


  </li></ul>
</li></ul>


  

<a name="1ShellCollectionIntro"></a>

## Collections

 XMLMISSING Collection XMLMISSING : A collection consists of documents. It is uniquely identified by it's collection identifier. It also has a unique name. 



 XMLMISSING Collection Identifier XMLMISSING : A collection identifier identifies a collection in a database. It is an integer and is unique within the database. 



 XMLMISSING Collection Name XMLMISSING : A collection name identifies a collection in a database. It is an string and is unique within the database. Unlike the collection identifier it is supplied by the creator of the collection. The collection name can consist of letters, digits and the characters <tt>_</tt> (underscore) and <tt>-</tt> (dash). Please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a> for more information on valid collection names. 



<a name="1ShellCollectionResource"></a>

## Address of a Collection

All collections in ArangoDB have an unique identifier. This collection identifier identifies a collection and is managed by ArangoDB. Each collection, in addition, has a unique name. This name is managed by the user. The interface allows you to access the collections as:

<tt>db._collection( XMLMISSING collection-identifier XMLMISSING )</tt>

or

<tt>db._collection( XMLMISSING collection-name XMLMISSING )</tt>

A collection is created by a  XMLMISSING db._create XMLMISSING  call, see <a href="ShellCollection#wiki-1ShellCollectionCreate">_create</a>.

For example: Assume that the collection identifier is <tt>7254820</tt> and the name is <tt>demo</tt>, then the collection can be accessed as:

<tt>db._collection("demo")</tt>

or

<tt>db._collection(7254820)</tt>

If no collection with such a name or identifier exists, then <tt>null</tt> is returned.

There is a short-cut

<tt>db. XMLMISSING collection-name XMLMISSING </tt>

This call will either return the collection named  XMLMISSING collection-name XMLMISSING  or create a new one with that name and a set of default properties.

<a name="1ShellCollectionShell"></a>

## Working with Collections

<a name="1ShellCollectionCollectionMethods"></a>

### Collection Methods

<a name="1ShellCollectionDrop"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .drop() XMLMISSING 

Drops a  XMLMISSING collection XMLMISSING  and all its indexes.



Drops a collection:

    arango> col = db.examples;
    [ArangoCollection 109757, "examples" (status unloaded)]
    arango> col.drop()
    arango> col;
    [ArangoCollection 109757, "examples" (status deleted)]
 



<a name="1ShellCollectionTruncate"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .truncate() XMLMISSING 

Truncates a  XMLMISSING collection XMLMISSING , removing all documents but keeping all its indexes.



Truncates a collection:

    arango> col = db.examples;
    [ArangoCollection 91022, "examples" (status new born)]
    arango> col.save({ "Hallo" : "World" });
    { "_id" : "91022/1532814", "_rev" : 1532814 }
    arango> col.count();
    1
    arango> col.truncate();
    arango> col.count();
    0
 



<a name="1ShellCollectionProperties"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .properties() XMLMISSING 

Returns an object containing all collection properties.

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li></ul>


<ul><li><tt>journalSize</tt> : The size of the journal in bytes.</li></ul>


 XMLMISSING  XMLMISSING collection XMLMISSING .properties( XMLMISSING properties XMLMISSING ) XMLMISSING 

Changes the collection properties.  XMLMISSING properties XMLMISSING  must be a object with one or more of the following attribute(s):

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li></ul>


<ul><li><tt>journalSize</tt> : The size of the journal in bytes.</li></ul>


Note that it is not possible to change the journal size after the journal or datafile has been created. Changing this parameter will only effect newly created journals. Also note that you cannot lower the journal size to less then size of the largest document already stored in the collection.



Read all properties

    arango> db.examples.properties()
    { "waitForSync" : false, "journalSize" : 33554432 }


Change a property

    arango> db.examples.properties({ waitForSync : false })
    { "waitForSync" : false, "journalSize" : 33554432 }
 



<a name="1ShellCollectionFigures"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .figures() XMLMISSING 

Returns an object containing all collection figures.

<ul><li><tt>alive.count</tt>: The number of living documents.</li><li><tt>alive.size</tt>: The total size in bytes used by all living documents.</li><li><tt>dead.count</tt>: The number of dead documents.</li><li><tt>dead.size</tt>: The total size in bytes used by all dead documents.</li><li><tt>dead.deletion</tt>: The total number of deletion markers.</li><li><tt>datafiles.count</tt>: The number of active datafiles.</li><li><tt>datafiles.fileSize</tt>: The total filesize of the active datafiles.</li><li><tt>journals.count</tt>: The number of journal files.</li><li><tt>journals.fileSize</tt>: The total filesize of the journal files.</li></ul>




    arango> db.demo.figures()
    { "numberDatafiles" : 1, "numberAlive" : 1, "numberDead" : 1, "sizeAlive" : 24, "sizeDead" : 24, "numberDeletion" : 1 }
 



<a name="1ShellCollectionLoad"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .load() XMLMISSING 

Loads a collection into memory.



    arango> col = db.example;
    [ArangoCollection 164208316, "example" (status unloading)]
    arango> col.load();
    arango> col;
    [ArangoCollection 164208316, "example" (status loaded)]
 



<a name="1ShellCollectionUnload"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .unload() XMLMISSING 

Starts unloading a collection from memory. Note that unloading is deferred until all query have finished.



    arango> col = db.example;
    [ArangoCollection 164208316, "example" (status loaded)]
    arango> col.unload();
    arango> col;
    [ArangoCollection 164208316, "example" (status unloaded)]
 



<a name="1ShellCollectionRename"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .rename( XMLMISSING new-name XMLMISSING ) XMLMISSING 

Renames a collection using the  XMLMISSING new-name XMLMISSING . The  XMLMISSING new-name XMLMISSING  must not already be used for a different collection.  XMLMISSING new-name XMLMISSING  must also be a valid collection name. For more information on valid collection names please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a>.

If renaming fails for any reason, an error is thrown.



    arango> c = db.example;
    [ArangoCollection 68519, "example" (status new born)]
    arango> c.rename("better-example");
    arango> c;
    [ArangoCollection 68519, "better-example" (status new born)]
 



<a name="1ShellCollectionDatabaseMethods"></a>

### Database Methods

<a name="1ShellCollectionRead"></a>
 XMLMISSING db._collection( XMLMISSING collection-identifier XMLMISSING ) XMLMISSING 

Returns the collection with the given identifier or null if no such collection exists.

 XMLMISSING db._collection( XMLMISSING collection-name XMLMISSING ) XMLMISSING 

Returns the collection with the given name or null if no such collection exists.



Get a collection by name:

    arango> db._collection("demo");
    [ArangoCollection 145387, "demo" (status loaded)]


Get a collection by id:

    arango> db._collection(145387);
    [ArangoCollection 145387, "demo" (status loaded)]


Unknown collection:

    arango> db._collection("unknown")
    null
 



<a name="1ShellCollectionCreate"></a>
 XMLMISSING db._create( XMLMISSING collection-name XMLMISSING ) XMLMISSING 

Creates a new collection named  XMLMISSING collection-name XMLMISSING . If the collection name already exists or if the name format is invalid, an error is thrown. For more information on valid collection names please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a>.

The type of the collection is automatically determined by the object that  XMLMISSING _create XMLMISSING  is invoked with:<ul><li>if invoked on <tt>db</tt>, a document collection will be created</li><li>if invoked on <tt>edges</tt>, an edge collection will be created</li></ul>


 XMLMISSING db._create( XMLMISSING collection-name XMLMISSING ,  XMLMISSING properties XMLMISSING ) XMLMISSING 

 XMLMISSING properties XMLMISSING  must be an object, with the following attribues:

<ul><li><tt>waitForSync</tt> (optional, default <tt>false</tt>): If <tt>true</tt> creating a document will only return after the data was synced to disk.</li></ul>


<ul><li><tt>journalSize</tt> (optional, default is a <a href="CommandLine#wiki-1CommandLineArango">configuration parameter</a>): The maximal size of a journal or datafile. Note that this also limits the maximal size of a single object. Must be at least 1MB.</li></ul>


<ul><li><tt>isSystem</tt> (optional, default is <tt>false</tt>): If true, create a system collection. In this case  XMLMISSING collection-name XMLMISSING  should start with an underscore. End users should normally create non-system collections only. API implementors may be required to create system collections in very special occasions, but normally a regular collection will do.</li></ul>




With defaults:

    arango> c = db._create("cars");
    [ArangoCollection 111137, "cars" (status loaded)]
    arango> c.properties()
    { "waitForSync" : false, "journalSize" : 33554432 }


With properties:

    arango> c = db._create("cars", { waitForSync : true, journalSize : 1024 * 1204 });
    [ArangoCollection 96384, "cars" (status loaded)]
    arango> c.properties()
    { "waitForSync" : true, "journalSize" : 1232896 }
 



<a name="1ShellCollectionReadAll"></a>
 XMLMISSING db._collections() XMLMISSING 

Returns all collections of the given database.



    arango> db.examples.load();
    arango> var d = db.demo;
    arango> db._collections();
    [[ArangoCollection 96393, "examples" (status loaded)], [ArangoCollection 1407113, "demo" (status new born)]]
 



<a name="1ShellCollectionReadShortCut"></a>
 XMLMISSING db. XMLMISSING collection-name XMLMISSING  XMLMISSING 

Returns the collection with the given  XMLMISSING collection-name XMLMISSING . If no such collection exists, create a collection named  XMLMISSING collection-name XMLMISSING  with the default properties.



    arango> db.examples;
    [ArangoCollection 110371, "examples" (status new born)]
 



<a name="1ShellCollectionDropDb"></a>
 XMLMISSING db._drop( XMLMISSING collection XMLMISSING ) XMLMISSING 

Drops a  XMLMISSING collection XMLMISSING  and all its indexes.

 XMLMISSING db._drop( XMLMISSING collection-identifier XMLMISSING ) XMLMISSING 

Drops a collection identified by  XMLMISSING collection-identifier XMLMISSING  and all its indexes. No error is thrown if there is no such collection.

 XMLMISSING db._drop( XMLMISSING collection-name XMLMISSING ) XMLMISSING 

Drops a collection named  XMLMISSING collection-name XMLMISSING  and all its indexes. No error is thrown if there is no such collection.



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
 



<a name="1ShellCollectionTruncateDb"></a>
 XMLMISSING db._truncate( XMLMISSING collection XMLMISSING ) XMLMISSING 

Truncates a  XMLMISSING collection XMLMISSING , removing all documents but keeping all its indexes.

 XMLMISSING db._truncate( XMLMISSING collection-identifier XMLMISSING ) XMLMISSING 

Truncates a collection identified by  XMLMISSING collection-identified XMLMISSING . No error is thrown if there is no such collection.

 XMLMISSING db._truncate( XMLMISSING collection-name XMLMISSING ) XMLMISSING 

Truncates a collection named  XMLMISSING collection-name XMLMISSING . No error is thrown if there is no such collection.



Truncates a collection:

    arango> col = db.examples;
    [ArangoCollection 91022, "examples" (status new born)]
    arango> col.save({ "Hallo" : "World" });
    { "_id" : "91022/1532814", "_rev" : 1532814 }
    arango> col.count();
    1
    arango> db._truncate(col);
    arango> col.count();
    0


Truncates a collection identified by name:

    arango> col = db.examples;
    [ArangoCollection 91022, "examples" (status new born)]
    arango> col.save({ "Hallo" : "World" });
    { "_id" : "91022/1532814", "_rev" : 1532814 }
    arango> col.count();
    1
    arango> db._truncate("examples");
    arango> col.count();
    0
 

 


