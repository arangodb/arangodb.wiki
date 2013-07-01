# Glossary

 <a href="CommandLine">prev</a> | <a href="UserManual">home</a> | next 
<ul><li><a href="Glossary#wiki-1GlossaryIntro">Glossary </a> </li>
</ul>


  

<a name="1GlossaryIntro"></a>

## Glossary 

 <tt>Collection</tt>: A collection consists of documents. It is uniquely identified by the server via its collection identifier. It also has a unique name that clients should use to identify and access it. Collections have a type that is specified by the user when the collection is created. There currently are <em>document</em> and <em>edge</em> collections. The default type is <em>document</em>. 



 <tt>Collection Identifier</tt>: A collection identifier identifies a collection in a database. It is a string value and is unique within the database. Up to including ArangoDB 1.1, the collection identifier has been a client's primary means to access collections. Starting with ArangoDB 1.2, clients should instead use a collection's unique name to access a collection instead of its identifier.

ArangoDB currently uses 64bit unsigned integer values to maintain collection ids internally. When returning collection ids to clients, ArangoDB will put them into a string to ensure the collection id is not clipped by clients that do not support big integers. Clients should treat the collection ids returned by ArangoDB as opaque strings when they store or use it locally.

Note: collection ids have been returned as integers up to including ArangoDB 1.1 



 <tt>Collection Name</tt>: A collection name identifies a collection in a database. It is a string and is unique within the database. Unlike the collection identifier it is supplied by the creator of the collection. The collection name must consist of letters, digits and the characters <tt>_</tt> (underscore), <tt>-</tt> (dash), and <tt>:</tt> (colon). Please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a> for more information on valid collection names. 



 <tt>Document</tt>: Documents in ArangoDB are JSON objects. These objects can be nested (to any depth) and may contains lists. Each document is uniquely identified by its document handle. 



 <tt>Document Etag</tt>: The document revision enclosed in double quotes. The revision is returned by several HTTP API methods in the <tt>Etag</tt> HTTP header. 



 <tt>Document Handle</tt>: A document handle uniquely identifies a document in the database. It is a string and consists of a collection name and a document key separated by <tt>/</tt>. 



 <tt>Document Key</tt>: A document key uniquely identifies a document in a given collection. It can and should be used by clients when specific documents are searched. Document keys are stored in the <tt>_key</tt> attribute of documents. The key values are automatically indexed by ArangoDB so looking up a document by its key is regularly a fast operation. The <tt>_key</tt> value of a document is immutable once the document has been created.

By default, ArangoDB will auto-generate a document key if no <tt>_key</tt> attribute is specified, and use the user-specified <tt>_key</tt> otherwise.

This behavior can be changed on a per-collection level by creating collections with the <tt>keyOptions</tt> attribute.

Using <tt>keyOptions</tt> it is possible to disallow user-specified keys completely, or to force a specific regime for auto-generating the <tt>_key</tt> values. 



 <tt>Document Revision</tt>: As ArangoDB supports MVCC, documents can exist in more than one revision. The document revision is the MVCC token used to identify a particular revision of a document. It is a string value currently containing an integer number and is unique within the list of document revisions for a single document. Document revisions can be used to conditionally update, replace or delete documents in the database. In order to find a particular revision of a document, you need the document handle and the document revision.

ArangoDB currently uses 64bit unsigned integer values to maintain document revisions internally. When returning document revisions to clients, ArangoDB will put them into a string to ensure the revision id is not clipped by clients that do not support big integers. Clients should treat the revision id returned by ArangoDB as an opaque string when they store or use it locally. This will allow ArangoDB to change the format of revision ids later if this should be required. Clients can use revisions ids to perform simple equality/non-equality comparisons (e.g. to check whether a document has changed or not), but they should not use revision ids to perform greater/less than comparisions with them to check if a document revision is older than one another, even if this might work for some cases.

Note: revision ids have been returned as integers up to including ArangoDB 1.1 



 <tt>Edge</tt>: Edges in ArangoDB are special documents. In addition to the internal attributes <tt>_key</tt>, <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_from</tt> and <tt>_to</tt>, which contain document handles, namely the start-point and the end-point of the edge.

<tt>_from</tt> and <tt>_to</tt> contain document handles, e.g.: 

    { "_from" : "myvertices/doc1", "_to" : "myvertices/doc2", ... } 


The values of <tt>_from</tt> and <tt>_to</tt> are immutable once saved. 



 <tt>Edge Collection</tt>: Edge collections are special collection that store edge documents. Edge documents are connection documents that reference other documents. The type of a collection must be specified when a collection is created and cannot be changed afterwards. 



 <tt>Index</tt>: Indexes are used to allow fast access to documents. For each collection there is always the primary index which is a hash index for the document key. This index cannot be dropped or changed.

Edge collections will also have an automatically created edges index, which cannot be modified.

Most user-land indexes can be created by defining the names of the attributes which should be indexed. Some index types allow indexing just one attribute (e.g. fulltext index) whereas other index types allow indexing multiple attributes.

Indexing system attributes such as <tt>_id</tt>, <tt>_key</tt>, <tt>_from</tt>, and <tt>_to</tt> is not supported by any index type. Manually creating an index that relies on any of these attributes is unsupported. 



 <tt>Index Handle</tt>: An index handle uniquely identifies an index in the database. It is a string and consists of a collection name and an index identifier separated by <tt>/</tt>. 



 <tt>Edges Index</tt>: An edges index is automatically created for edge collections. It contains connections between vertex documents and is invoked when the connecting edges of a vertex are queried. There is no way to explicitly create or delete edge indexes. 



 <tt>Fulltext Index</tt>: A fulltext index can be used to find words, or prefixes of words inside documents. A fulltext index can be set on one attribute only, and will index all words contained in documents that have a textual value in this attribute. Only words with a (specifyable) minimum length are indexed. Word tokenisation is done using the word boundary analysis provided by libicu, which is taking into account the selected language provided at server start. Words are indexed in their lower-cased form. The index supports complete match queries (full words) and prefix queries. 



 <tt>Geo Index</tt>: A geo index is used to find places on the surface of the earth fast. 



 <tt>Hash Index</tt>: A hash index is used to find documents based on examples. 



 <tt>Priority Queue</tt>: A priority queue based on an attribute of the documents. 



 <tt>Skiplist Index</tt>: A skiplist is used to find ranges of documents. 



 <tt>Key Generator</tt>: ArangoDB allows using key generators for each collection. Key generators have the purpose of auto-generating values for the <tt>_key</tt> attribute of a document if none was specified by the user.

By default, ArangoDB will use the <tt>traditional</tt> key generator. The <tt>traditional</tt> key generator will auto-generate key values that are strings with ever-increasing numbers. The increment values it uses are non-deterministic.

Contrary, the <tt>autoincrement</tt> key generator will auto-generate deterministic key values. Both the start value and the increment value can be defined when the collection is created. The default start value is 0 and the default increment is 1, meaning the key values it will create by default are: 

    1, 2, 3, 4, 5, ...


When creating a collection with the <tt>autoincrement</tt> key generator and an <tt>increment</tt> of <tt>5</tt>, the generated keys would be: 

    1, 6, 11, 16, 21, ...__~3__ 

 


