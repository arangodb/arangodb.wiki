<b>Collection</b>: A collection consists of documents. It is uniquely identified by it's collection identifier. It also has a unique name. 



<b>Collection Identifier</b>: A collection identifier identifies a collection in a database. It is an integer and is unique within the database. 



<b>Collection Name</b>: A collection name identifies a collection in a database. It is an string and is unique within the database. Unlike the collection identifier it is supplied by the creator of the collection. The collection name can consist of letters, digits and the characters <tt>_</tt> (underscore) and <tt>-</tt> (dash). Please refer to <a href="NamingConventions">Naming Conventions in ArangoDB</a> for more information on valid collection names. 



<b>Document</b>: Documents in ArangoDB are JSON objects. These objects can be nested (to any depth) and may contains lists. Each document is uniquely identified by its document handle. 



<b>Document Etag</b>: The document revision enclosed in double quotes. The revision is returned by several HTTP API methods in the <tt>Etag</tt> HTTP header. 



<b>Document Handle</b>: A document handle uniquely identifies a document in the database. It is a string and consists of a collection identifier and a document identifier separated by <tt>/</tt>. 



<b>Document Identifier</b>: A document identifier identifies a document in a given collection. It is an integer and is unique within the collection of the document. Currently, ArangoDB uses 64bit unsigned integers for document identifiers but this is an implementation detail that clients should not rely on. Additionally, as this datatype is not portable to all client languages, clients should rather use strings to store document identifiers locally. 



<b>Document Revision</b>: As ArangoDB supports MVCC, documents can exist in more than one revision. The document revision is the MVCC token used to identify a particular revision of a document. It is an integer and unique within the list of document revision for a single document. Earlier revisions of a document have smaller numbers. Document revisions can be used to conditionally update, replace or delete documents in the database. In order to find a particular revision of a document, you need the document handle and the document revision.

ArangoDB currently uses 64bit unsigned integer values for document revisions. As this datatype is not portable to all client languages, clients should rather use strings to store document revision ids locally. 



<b>Edge</b>: Edges in ArangoDB are special documents. In addition to the internal attributes <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_from</tt> and <tt>_to</tt>, which contain document handles, namely the start-point and the end-point of the edge. 



<b>Edge Collection</b>: Edge collections are special collection where edge documents live. Instead of using <tt>db</tt>, one must use <tt>edges</tt> to access the edge collection. 



<b>Geo Index</b>: A geo index is used to find places on the surface of the earth fast. 



<b>Hash Index</b>: A hash index is used to find documents based on examples. 



<b>Index</b>: Indexes are used to allow fast access to documents. For each collection there is always the primary index which is a hash index for the document identifier. 



<b>Index Handle</b>: An index handle uniquely identifies an index in the database. It is a string and consists of a collection identifier and a index identifier separated by <tt>/</tt>. 



<b>Priority Queue</b>: A priority queue based on an attribute of the documents. 



<b>Skiplist Index</b>: A skiplist is used to find ranges of documents. 

 


