# Handling Indexes

This is an introduction to ArangoDB's interface for indexs in general. There are special sections for <a href="IndexCap">cap constraints</a>, <a href="IndexGeo">geo-spatial indexes</a>, <a href="IndexHash">hash indexes</a>, and <a href="IndexSkiplist">skip-lists</a>.

<ul><li><a href="ShellIndex">Handling Indexes</a> <ul><li><a href="ShellIndex#wiki-1ShellIndexIntro">Indexes, Identifiers, Handles</a> </li><li><a href="ShellIndex#wiki-1ShellIndexResource">Address and ETag of an Index</a> </li><li><a href="ShellIndex#wiki-1ShellIndexShell">Working with Indexes</a> <ul><li><a href="ShellIndex#wiki-1ShellIndexCollectionMethods">Collection Methods</a> <ul><li><a href="ShellIndex#wiki-1ShellIndexRead">collection.index</a> </li><li><a href="ShellIndex#wiki-1ShellIndexReadAll">collection.getIndexes</a> </li><li><a href="ShellIndex#wiki-1ShellIndexDelete">collection.dropIndex</a> </li></ul>
</li><li><a href="ShellIndex#wiki-1ShellIndexDatabaseMethods">Database Methods</a> <ul><li><a href="ShellIndex#wiki-1ShellIndexDbRead">db._index</a> </li><li><a href="ShellIndex#wiki-1ShellIndexDbDelete">db._dropIndex</a> </li></ul>
</li></ul>


  </li></ul>
</li></ul>


  

<a name="1ShellIndexIntro"></a>

## Indexes, Identifiers, Handles

  Index  : Indexes are used to allow fast access to documents. For each collection there is always the primary index which is a hash index for the document identifier. 



  Index Handle  : An index handle uniquely identifies an index in the database. It is a string and consists of a collection identifier and a index identifier separated by <tt>/</tt>. 



  Geo Index  : A geo index is used to find places on the surface of the earth fast. 



  Hash Index  : A hash index is used to find documents based on examples. 



  Skiplist Index  : A skiplist is used to find ranges of documents. 



<a name="1ShellIndexResource"></a>

## Address and ETag of an Index

All indexs in ArangoDB have an index handle. This handle uniquely defines an index and is managed by ArangoDB. The interface allows you to access the indexs of a collection as:

<tt>db.  collection  .index(  index-handle  )</tt>

For example: Assume that the index handle, which is stored in the <tt>_id</tt> field of the index, is <tt>7254820/362549736</tt> and the index lives in a collection named   demo  , then that index can be accessed as:

<tt>db.demo.index("7254820/362549736")</tt>

Because the index handle is unique within the database, you can leave out the   collection   and use the shortcut:

<tt>db._index("7254820/362549736")</tt>

<a name="1ShellIndexShell"></a>

## Working with Indexes

<a name="1ShellIndexCollectionMethods"></a>

### Collection Methods

<a name="1ShellIndexRead"></a>
    collection  .index(  index-handle  )  

Returns the index with   index-handle   or null if no such index exists.



<pre>arango> db.example.getIndexes().map(function(x) { return x.id; });
["93013/0"]
arango> db.example.index("93013/0");
{ "id" : "93013/0", "type" : "primary", "fields" : ["_id"] }
</pre> 

 <hr>



<a name="1ShellIndexReadAll"></a>
  getIndexes()  

Returns a list of all indexes defined for the collection.



    arango> db.demo.getIndexes()
    [
      { "id" : "1439003/0", 
        "type" : "primary",
        "fields" : ["_id"]
      }, 
      { 
        "id" : "1439003/2290971", 
        "unique" : true, 
        "type" : "hash", 
        "fields" : ["a"] 
      }, 
      { 
        "id" : "1439003/2946331",
        "unique" : false, 
        "type" : "hash", 
        "fields" : ["b"] 
      },
      { 
        "id" : "1439003/3077403", 
        "unique" : false, 
        "type" : "skiplist", 
        "fields" : ["c"]
      }
    ]
 

 <hr>



<a name="1ShellIndexDelete"></a>
    collection  .dropIndex(  index  )  

Drops the index. If the index does not exist, then <tt>false</tt> is returned. If the index existed and was dropped, then <tt>true</tt> is returned. Note that you cannot drop the primary index.

    collection  .dropIndex(  index-handle  )  

Same as above. Instead of an index an index handle can be given.



    arango> db.example.ensureSkiplist("a", "b");
    { "id" : "73650/991154", "unique" : false, "type" : "skiplist", "fields" : ["a", "b"], "isNewlyCreated" : true }
    
    arango> i = db.example.getIndexes();
    [{ "id" : "73650/0", "type" : "primary", "fields" : ["_id"] },
     { "id" : "73650/991154", "unique" : false, "type" : "skiplist", "fields" : ["a", "b"] }]
    
    arango> db.example.dropIndex(i[0])
    false
    
    arango> db.example.dropIndex(i[1].id)
    true
    
    arango> i = db.example.getIndexes();
    [{ "id" : "73650/0", "type" : "primary", "fields" : ["_id"] }]
 

 <hr>



<a name="1ShellIndexDatabaseMethods"></a>

### Database Methods

<a name="1ShellIndexDbRead"></a>
  db._index(  index-handle  )  

Returns the index with   index-handle   or null if no such index exists.



    arango> db.example.getIndexes().map(function(x) { return x.id; });
    ["93013/0"]
    arango> db._index("93013/0");
    { "id" : "93013/0", "type" : "primary", "fields" : ["_id"] }
 

 <hr>



<a name="1ShellIndexDbDelete"></a>
  db._dropIndex(  index  )  

Drops the   index  . If the index does not exists, then <tt>false</tt> is returned. If the index existed and was dropped, then <tt>true</tt> is returned. Note that you cannot drop the primary index.

  db._dropIndex(  index-handle  )  

Drops the index with   index-handle  .



    arango> db.example.ensureSkiplist("a", "b");
    { "id" : "73650/1577138", "unique" : false, "type" : "skiplist", "fields" : ["a", "b"], "isNewlyCreated" : true }
    
    arango> i = db.example.getIndexes();
    [{ "id" : "73650/0", "type" : "primary", "fields" : ["_id"] },
     { "id" : "73650/1577138", "unique" : false, "type" : "skiplist", "fields" : ["a", "b"] }]
    
    arango> db._dropIndex(i[0]);
    false
    
    arango> db._dropIndex(i[1].id);
    true
    
    arango> i = db.example.getIndexes();
    [{ "id" : "73650/0", "type" : "primary", "fields" : ["_id"] }]
 

 


