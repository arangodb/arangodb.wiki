<b>Collection</b>: A collection consists of documents. It is uniquely identified by it's collection identifier. It also has a unique name. 




<b>Collection Identifier</b>: A collection identifier identifies a collection in a database. It is an integer and is unique within the database. 




<b>Document</b>: Documents in AvocadoDB are JSON objects. These objects can be nested (to any depth) and may contains lists. Each document is unique identified by its document handle. 




<b>Document Handle</b>: A document handle uniquely identifies a document in the database. It is a string and consists of a collection identifier and a document identifier separated by <tt>/</tt>. 




<b>Document Etag</b>: The document revision enclosed in double quotes. 




<b>Document Identifier</b>: A document identifier identifies a document in a given collection. It is an integer and is unique within the collection of the document. 




<b>Document Revision</b>: As AvocaodDB supports MVCC, documents can exist in more than one revision. The document revision is the MVCC token used to identify a particular revision of a document. It is an integer and unique within the list of document revision for a single document. Earlier revision of a document have smaller numbers. In order to find a particular revision of a document, you need the document handle and the document revision. 




<b>Edge</b>: Edges in AvocadoDB are special documents. In addition to the internal attributes <tt>_id</tt> and <tt>_rev</tt>, they have two attributes <tt>_form</tt> and <tt>_to</tt>, which contain document handles namely the start-point and the end-point of the edge. 




<b>Index</b>: Indexes are used to allow fast access to documents. For each collection there is always the primary index which is a hash index for the document identifier. 




<b>Geo Index</b>: A geo index is used to find places on the surface of the earth fast. 




<b>Hash Index</b>: A hash index is used to find documents based on examples. 




<b>Skiplist Index</b>: A skiplist is used to find ranges of documents. 


 


