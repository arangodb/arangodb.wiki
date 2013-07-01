# Handling Indexes

 <a href="DbaManualBasics">prev</a> | <a href="DbaManual">home</a> | <a href="IndexCap">next</a> 
<ul><li><a href="HandlingIndexes">Handling Indexes</a>
<ul><li><a href="HandlingIndexes#wiki-1HandlingIndexesIntro">Indexes, Identifiers, Handles </a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesResource">Address and ETag of an Index </a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesShell">Working with Indexes </a>
<ul><li><a href="HandlingIndexes#wiki-1HandlingIndexesCollectionMethods">Collection Methods </a>
<ul><li><a href="HandlingIndexes#wiki-1HandlingIndexesRead">collection.index</a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesReadAll">collection.getIndexes</a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesDelete">collection.dropIndex</a></li>
</ul>
</li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesDatabaseMethods">Database Methods </a>
<ul><li><a href="HandlingIndexes#wiki-1HandlingIndexesDbRead">db._index</a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesDbDelete">db._dropIndex</a> </li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HandlingIndexesIntro"></a>

## Indexes, Identifiers, Handles 

This is an introduction to ArangoDB's interface for indexs in general. There are special sections for


<ul><li><a href="IndexCap">cap constraints</a>,</li>
<li><a href="IndexGeo">geo-spatial indexes</a>,</li>
<li><a href="IndexHash">hash indexes</a>,</li>
<li>and <a href="IndexSkiplist">skip-lists</a>.</li>
</ul>


 <tt>Index</tt>: Indexes are used to allow fast access to documents. For each collection there is always the primary index which is a hash index for the document key. This index cannot be dropped or changed.

Edge collections will also have an automatically created edges index, which cannot be modified.

Most user-land indexes can be created by defining the names of the attributes which should be indexed. Some index types allow indexing just one attribute (e.g. fulltext index) whereas other index types allow indexing multiple attributes.

Indexing system attributes such as <tt>_id</tt>, <tt>_key</tt>, <tt>_from</tt>, and <tt>_to</tt> is not supported by any index type. Manually creating an index that relies on any of these attributes is unsupported. 



 <tt>Index Handle</tt>: An index handle uniquely identifies an index in the database. It is a string and consists of a collection name and an index identifier separated by <tt>/</tt>. 



 <tt>Geo Index</tt>: A geo index is used to find places on the surface of the earth fast. 



 <tt>Hash Index</tt>: A hash index is used to find documents based on examples. 



 <tt>Edges Index</tt>: An edges index is automatically created for edge collections. It contains connections between vertex documents and is invoked when the connecting edges of a vertex are queried. There is no way to explicitly create or delete edge indexes. 



 <tt>Skiplist Index</tt>: A skiplist is used to find ranges of documents. 



 <tt>Fulltext Index</tt>: A fulltext index can be used to find words, or prefixes of words inside documents. A fulltext index can be set on one attribute only, and will index all words contained in documents that have a textual value in this attribute. Only words with a (specifyable) minimum length are indexed. Word tokenisation is done using the word boundary analysis provided by libicu, which is taking into account the selected language provided at server start. Words are indexed in their lower-cased form. The index supports complete match queries (full words) and prefix queries. 



<a name="1HandlingIndexesResource"></a>

## Address and ETag of an Index 

All indexes in ArangoDB have an index handle. This handle uniquely defines an index and is managed by ArangoDB. The interface allows you to access the indexs of a collection as:

db. <tt>collection</tt>.index( <tt>index-handle</tt>)

For example: Assume that the index handle, which is stored in the <tt>_id</tt> attribute of the index, is <tt>demo/362549736</tt> and the index lives in a collection named  <tt>demo</tt>, then that index can be accessed as: 

    db.demo.index("demo/362549736")


Because the index handle is unique within the database, you can leave out the  <tt>collection</tt> and use the shortcut: 

    db._index("demo/362549736")


<a name="1HandlingIndexesShell"></a>

## Working with Indexes 

<a name="1HandlingIndexesCollectionMethods"></a>

### Collection Methods 

<a name="1HandlingIndexesRead"></a>
 <tt> <tt>collection</tt>.index( <tt>index-handle</tt>) </tt>

Returns the index with  <tt>index-handle</tt> or null if no such index exists.



<pre>arango&gt; db.example.getIndexes().map(function(x) { return x.id; });
["93013/0"]
arango&gt; db.example.index("93013/0");
{ "id" : "93013/0", "type" : "primary", "fields" : ["_id"] }
</pre> 



<a name="1HandlingIndexesReadAll"></a>
 <tt>getIndexes()</tt>

Returns a list of all indexes defined for the collection.





    arango> db.demo.getIndexes()
    [
      { "id" : "demo/0", 
        "type" : "primary",
        "fields" : ["_id"]
      }, 
      { 
        "id" : "demo/2290971", 
        "unique" : true, 
        "type" : "hash", 
        "fields" : ["a"] 
      }, 
      { 
        "id" : "demo/2946331",
        "unique" : false, 
        "type" : "hash", 
        "fields" : ["b"] 
      },
      { 
        "id" : "demo/3077403", 
        "unique" : false, 
        "type" : "skiplist", 
        "fields" : ["c"]
      }
    ]
 



<a name="1HandlingIndexesDelete"></a>
 <tt> <tt>collection</tt>.dropIndex( <tt>index</tt>) </tt>

Drops the index. If the index does not exist, then <tt>false</tt> is returned. If the index existed and was dropped, then <tt>true</tt> is returned. Note that you cannot drop the primary index.

 <tt> <tt>collection</tt>.dropIndex( <tt>index-handle</tt>) </tt>

Same as above. Instead of an index an index handle can be given.





    arango> db.example.ensureSkiplist("a", "b");
    { "id" : "example/991154", "unique" : false, "type" : "skiplist", "fields" : ["a", "b"], "isNewlyCreated" : true }
    
    arango> i = db.example.getIndexes();
    [{ "id" : "example/0", "type" : "primary", "fields" : ["_id"] },
     { "id" : "example/991154", "unique" : false, "type" : "skiplist", "fields" : ["a", "b"] }]
    
    arango> db.example.dropIndex(i[0])
    false
    
    arango> db.example.dropIndex(i[1].id)
    true
    
    arango> i = db.example.getIndexes();
    [{ "id" : "example/0", "type" : "primary", "fields" : ["_id"] }]
 



<a name="1HandlingIndexesDatabaseMethods"></a>

### Database Methods 

<a name="1HandlingIndexesDbRead"></a>
 <tt>db._index(<tt>index-handle</tt>) </tt>

Returns the index with  <tt>index-handle</tt> or null if no such index exists.





    arango> db.example.getIndexes().map(function(x) { return x.id; });
    ["example/0"]
    arango> db._index("example/0");
    { "id" : "example/0", "type" : "primary", "fields" : ["_id"] }
 



<a name="1HandlingIndexesDbDelete"></a>
 <tt>db._dropIndex(<tt>index</tt>) </tt>

Drops the  <tt>index</tt>. If the index does not exists, then <tt>false</tt> is returned. If the index existed and was dropped, then <tt>true</tt> is returned. Note that you cannot drop the primary index.

 <tt>db._dropIndex(<tt>index-handle</tt>) </tt>

Drops the index with  <tt>index-handle</tt>.





    arango> db.example.ensureSkiplist("a", "b");
    { "id" : "example/1577138", "unique" : false, "type" : "skiplist", "fields" : ["a", "b"], "isNewlyCreated" : true }
    
    arango> i = db.example.getIndexes();
    [{ "id" : "example/0", "type" : "primary", "fields" : ["_id"] },
     { "id" : "example/1577138", "unique" : false, "type" : "skiplist", "fields" : ["a", "b"] }]
    
    arango> db._dropIndex(i[0]);
    false
    
    arango> db._dropIndex(i[1].id);
    true
    
    arango> i = db.example.getIndexes();
    [{ "id" : "example/0", "type" : "primary", "fields" : ["_id"] }]
 

 


