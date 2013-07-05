# Handling Documents

 <a href="HandlingCollections">prev</a> | <a href="UserManual">home</a> | <a href="HandlingEdges">next</a> 
<ul><li><a href="HandlingDocuments">Handling Documents</a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsIntro">Documents, Identifiers, Handles </a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsResource">Address and ETag of a Document </a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsShell">Working with Documents </a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsCollectionMethods">Collection Methods </a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsRead">collection.document</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsAny">collection.any</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsCreate">collection.save</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsReplace">collection.replace</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsUpdate">collection.update</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsRemove">collection.remove</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsRemoveByExample">collection.removeByExample</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsReplaceByExample">collection.replaceByExample</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsUpdateByExample">collection.updateByExample</a></li>
</ul>
</li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsDatabaseMethods">Database Methods </a>
<ul><li><a href="HandlingDocuments#wiki-1HandlingDocumentsDbRead">db._document</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsDbReplace">db._replace</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsDbUpdate">db._update</a></li>
<li><a href="HandlingDocuments#wiki-1HandlingDocumentsDbRemove">db._remove</a> </li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HandlingDocumentsIntro"></a>

## Documents, Identifiers, Handles 

This is an introduction to ArangoDB's interface for documents and how handle documents from the JavaScript shell <em>arangosh</em>. For other languages see the corresponding language API.

 <tt>Document</tt>: Documents in ArangoDB are JSON objects. These objects can be nested (to any depth) and may contains lists. Each document is uniquely identified by its document handle. 



For example:



    { 
      "firstName" : "Hugo", 
      "lastName" : "Schlonz", 
      "address" : { 
        "city" : "Hier", 
        "street" : "Strasse 1" 
      }, 
      "hobbies" : [ 
        "swimming", 
        "biking", 
        "programming" 
      ], 
      "_id" : "demo/schlonz", 
      "_rev" : "20109028", 
      "_key" : "schlonz" 
    }
 All documents contain special attributes: the document handle in <tt>_id</tt>, the document's unique key in <tt>_key</tt> and and the etag aka document revision in <tt>_rev</tt>. The value of the <tt>_key</tt> attribute can be specified by the user when creating a document. <tt>_id</tt> and <tt>_key</tt> values are immutable once the document has been created. The <tt>_rev</tt> value is maintained by ArangoDB autonomously.

 <tt>Document Handle</tt>: A document handle uniquely identifies a document in the database. It is a string and consists of a collection name and a document key separated by <tt>/</tt>. 



 <tt>Document Revision</tt>: As ArangoDB supports MVCC, documents can exist in more than one revision. The document revision is the MVCC token used to identify a particular revision of a document. It is a string value currently containing an integer number and is unique within the list of document revisions for a single document. Document revisions can be used to conditionally update, replace or delete documents in the database. In order to find a particular revision of a document, you need the document handle and the document revision.

ArangoDB currently uses 64bit unsigned integer values to maintain document revisions internally. When returning document revisions to clients, ArangoDB will put them into a string to ensure the revision id is not clipped by clients that do not support big integers. Clients should treat the revision id returned by ArangoDB as an opaque string when they store or use it locally. This will allow ArangoDB to change the format of revision ids later if this should be required. Clients can use revisions ids to perform simple equality/non-equality comparisons (e.g. to check whether a document has changed or not), but they should not use revision ids to perform greater/less than comparisions with them to check if a document revision is older than one another, even if this might work for some cases.

Note: revision ids have been returned as integers up to including ArangoDB 1.1 



 <tt>Document Etag</tt>: The document revision enclosed in double quotes. The revision is returned by several HTTP API methods in the <tt>Etag</tt> HTTP header. 



<a name="1HandlingDocumentsResource"></a>

## Address and ETag of a Document 

All documents in ArangoDB have a document handle. This handle uniquely defines a document and is managed by ArangoDB. The interface allows you to access the documents of a collection as:

db. <tt>collection</tt>.documet( <tt>document-handle</tt>)

For example: Assume that the document handle, which is stored in the <tt>_id</tt> field of the document, is <tt>demo/362549</tt> and the document lives in a collection named  <tt>demo</tt>, then that document can be accessed as: 

    db.demo.document("demo/362549736")


Because the document handle is unique within the database, you can leave out the  <tt>collection</tt> and use the shortcut: 

    db._document("demo/362549736")


Each document also has a document revision or etag with is returned in the <tt>_rev</tt> field when requesting a document. The document's key is returned in the <tt>_key</tt> attribute.

<a name="1HandlingDocumentsShell"></a>

## Working with Documents 

<a name="1HandlingDocumentsCollectionMethods"></a>

### Collection Methods 

<a name="1HandlingDocumentsRead"></a>
 <tt> <tt>collection</tt>.document( <tt>document</tt>) </tt>

The  <tt>document</tt> method finds a document given it's identifier. It returns the document. Note that the returned document contains two pseudo-attributes, namely <tt>_id</tt> and <tt>_rev</tt>. <tt>_id</tt> contains the document-handle and <tt>_rev</tt> the revision of the document.

An error is thrown if there <tt>_rev</tt> does not longer match the current revision of the document.

An error is also thrown if the document does not exist.

 <tt> <tt>collection</tt>.document( <tt>document-handle</tt>) </tt>

As before. Instead of document a  <tt>document-handle</tt> can be passed as first argument.



Returns the document for a document-handle:

<pre>arango&gt; db.example.document("1432124/2873916");
{ "_id" : "1432124/2873916", "_rev" : "2873916", "Hello" : "World" }
</pre>

An error is raised if the document is unknown:

<pre>arango&gt; db.example.document("1432124/123456");
JavaScript exception in file '(arango)' at 1,12:
  [ArangoError 1202: document not found: document not found]
!db.example.document("1432124/123456");
!           ^
</pre>

An error is raised if the handle is invalid:

<pre>arango&gt; db.example.document("12345");
JavaScript exception in file '(arango)' at 1,12:
  [ArangoError 10: bad parameter: &lt;document-identifier&gt; must be a document identifier]
!db.example.document("12345");
!           ^
</pre> 



<a name="1HandlingDocumentsAny"></a>
 <tt> <tt>collection</tt>.any() </tt>

The  <tt>any</tt> method returns a random document from the collection. It returns <tt>null</tt> if the collection is empty.



<pre>arangod&gt; db.example.any()
{ "_id" : "example/222716379559", "_rev" : "222716379559", "Hello" : "World" }
</pre> 



<a name="1HandlingDocumentsCreate"></a>
 <tt> <tt>collection</tt>.save( <tt>data</tt>) </tt>

Creates a new document in the  <tt>collection</tt> from the given  <tt>data</tt>. The  <tt>data</tt> must be a hash array. It must not contain attributes starting with <tt>_</tt>.

The method returns a document with the attributes <tt>_id</tt> and <tt>_rev</tt>. The attribute <tt>_id</tt> contains the document handle of the newly created document, the attribute <tt>_rev</tt> contains the document revision.

 <tt> <tt>collection</tt>.save( <tt>data</tt>,  <tt>waitForSync</tt>) </tt>

Creates a new document in the  <tt>collection</tt> from the given  <tt>data</tt> as above. The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document creation operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.





    arango> db.example.save({ Hello : "World" })
    { "_id" : "1432124/3175486", "_rev" : "3175486" }
    
    arango> db.example.save({ Hello : "World" }, true)
    { "_id" : "1432124/3179437", "_rev" : "3179437" }
 



<a name="1HandlingDocumentsReplace"></a>
 <tt> <tt>collection</tt>.replace( <tt>document</tt>,  <tt>data</tt>) </tt>

Replaces an existing  <tt>document</tt>. The  <tt>document</tt> must be a document in the current collection. This document is then replaced with the  <tt>data</tt> given as second argument.

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

 <tt> <tt>collection</tt>.replace( <tt>document</tt>,  <tt>data</tt>, true) </tt>

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

 <tt> <tt>collection</tt>.replace( <tt>document</tt>,  <tt>data</tt>, true,  <tt>waitForSync</tt>) </tt>

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document replacement operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 <tt> <tt>collection</tt>.replace( <tt>document-handle</tt>,  <tt>data</tt>) </tt>

As before. Instead of document a  <tt>document-handle</tt> can be passed as first argument.



Create and update a document:



    arango> a1 = db.example.save({ a : 1 });
    { "_id" : "1432124/3903044", "_rev" : "3903044" }
    arango> a2 = db.example.replace(a1, { a : 2 });
    { "_id" : "1432124/3903044", "_rev" : "3968580", "_oldRev" : 3903044 }
    arango> a3 = db.example.replace(a1, { a : 3 });
    JavaScript exception in file '(arango)' at 1,17: [ArangoError 1200: conflict: cannot replace document]
    !a3 = db.example.replace(a1, { a : 3 })
    !                ^
    arango> a4 = db.example.replace(a1, { a : 4 }, true);
    { "_id" : "1432124/3903044", "_rev" : "4034116", "_oldRev" : 3968580 }


Use a document handle:



    arango> a5 = db.example.replace("1432124/3903044", { a : 5 });
    { "_id" : "1432124/3903044", "_rev" : "4099652", "_oldRev" : 4034116 }
 



<a name="1HandlingDocumentsUpdate"></a>
 <tt> <tt>collection</tt>.update( <tt>document</tt>,  <tt>data</tt>,  <tt>overwrite</tt>,  <tt>keepNull</tt>,  <tt>waitForSync</tt>) </tt>

Updates an existing  <tt>document</tt>. The  <tt>document</tt> must be a document in the current collection. This document is then patched with the  <tt>data</tt> given as second argument. The optional  <tt>overwrite</tt> parameter can be used to control the behavior in case of version conflicts (see below). The optional  <tt>keepNull</tt> parameter can be used to modify the behavior when handling <tt>null</tt> values. Normally, <tt>null</tt> values are stored in the database. By setting the  <tt>keepNull</tt> parameter to <tt>false</tt>, this behavior can be changed so that all attributes in  <tt>data</tt> with <tt>null</tt> values will be removed from the target document.

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document update operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

 <tt> <tt>collection</tt>.update( <tt>document</tt>,  <tt>data</tt>, true) </tt>

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

 <tt> <tt>collection</tt>.update( <tt>document-handle</tt>,  <tt>data</tt>) </tt>

As before. Instead of document a  <tt>document-handle</tt> can be passed as first argument.



Create and update a document:



    arango> a1 = db.example.save({"a" : 1});
    { error : false, _id : "17170323/18612115", _rev : "18612115" }
    arango> a2 = db.example.update(a1, {"b" : 2, "c" : 3});
    { error : false, _id : "17170323/18612115", _rev : "18874259" }
    arango> a3 = db.example.update(a1, {"d" : 4});
    JavaScript exception in file 'client/client.js' at 1876,7: [ArangoError 1200: precondition failed]
    !      throw new ArangoError(requestResult);
    !      ^
    arango> a4 = db.example.update(a2, {"e" : 5, "f" : 6 });
    { error : false, _id : "17170323/18612115", _rev : "19267475" }
    arango> db.example.document(a4);
    { a : 1, b : 2, c : 3, e : 5, f : 6, _id : "17170323/18612115", _rev : "19267475" }
    
    arango> a5 = db.example.update(a4, {"a" : 1, c : 9, e : 42 });
    { error : false, _id : "17170323/18612115", _rev : "19333011" }
    arango> db.example.document(a5);
    { a : 1, b : 2, c : 9, e : 42, f : 6, _id : "17170323/18612115", _rev : "19333011" }


Use a document handle:



    arango> a6 = db.example.update("17170323/18612115", { "x" : 1, "y" : 2 });
    { error : false, _id : "17170323/18612115", _rev : "19595155" }


Use the keepNull parameter to remove attributes with null values:



    arango> db.example.save({"a" : 1});
    { error : false, _id : "17170323/19988371", _rev : "19988371" }
    arango> db.example.update("17170323/19988371", { "b" : null, "c" : null, "d" : 3 });
    { error : false, _id : "17170323/19988371", _rev : "20119443" }
    arango> db.example.document("17170323/19988371");
    { b : null, c : null, a : 1, d : 3, _id : "17170323/19988371", _rev : "20119443" }
    
    arango> db.example.update("17170323/19988371", { "a" : null }, false, false);
    { error : false, _id : "17170323/19988371", _rev : "20250515" }
    arango> db.example.document("17170323/19988371");
    { b : null, c : null, d : 3, _id : "17170323/19988371", _rev : "20250515" }
    arango> db.example.update("17170323/19988371", { "b" : null, "c": null, "d": null }, false, false);
    { error : false, _id : "17170323/19988371", _rev : "20381587" }
    arango> db.example.document("17170323/19988371");
    { _id : "17170323/19988371", _rev : "20381587" }


Patching array values:



    arango> db.example.save({"a" : { "one" : 1, "two" : 2, "three" : 3 }, "b" : { }});
    { error : false, _id : "17170323/20774803", _rev : "20774803" }
    arango> db.example.update("17170323/20774803", {"a" : { "four" : 4 }, "b" : { "b1" : 1 }});
    { error : false, _id : "17170323/20774803", _rev : "21168019" }
    arango> db.example.document("17170323/20774803");
    { a : { one : 1, two : 2, three : 3, four : 4 }, b : { b1 : 1 }, _id : "17170323/20774803", _rev : "21168019" }
    
    arango> db.example.update("17170323/20774803", {"a" : { "one" : null }, "b" : null }, false, false);
    { error : false, _id : "17170323/20774803", _rev : "21364627" }
    arango> db.example.document("17170323/20774803");
    { a : { two : 2, three : 3, four : 4 }, _id : "17170323/20774803", _rev : "21364627" }
 



<a name="1HandlingDocumentsRemove"></a>
 <tt> <tt>collection</tt>.remove( <tt>document</tt>) </tt>

Removes a document. If there is revision mismatch, then an error is thrown.

 <tt> <tt>collection</tt>.remove( <tt>document</tt>, true) </tt>

Removes a document. If there is revision mismatch, then mismatch is ignored and document is deleted. The function returns <tt>true</tt> if the document existed and was deleted. It returns <tt>false</tt>, if the document was already deleted.

 <tt> <tt>collection</tt>.remove( <tt>document</tt>, true,  <tt>waitForSync</tt>) </tt>

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document deletion operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 <tt> <tt>collection</tt>.remove( <tt>document-handle</tt>,  <tt>data</tt>) </tt>

As before. Instead of document a  <tt>document-handle</tt> can be passed as first argument.



Remove a document:

<pre>arango&gt; a1 = db.example.save({ a : 1 });
{ "_id" : "116308/3449537", "_rev" : "3449537" }
arango&gt; db.example.document(a1);
{ "_id" : "116308/3449537", "_rev" : "3449537", "a" : 1 }
arango&gt; db.example.remove(a1);
true
arango&gt; db.example.document(a1);
JavaScript exception in file '(arango)' at 1,12: [ArangoError 1202: document not found: document not found]
!db.example.document(a1);
!           ^
</pre>

Remove a document with a conflict:

<pre>arango&gt; a1 = db.example.save({ a : 1 });
{ "_id" : "116308/3857139", "_rev" : "3857139" }
arango&gt; a2 = db.example.replace(a1, { a : 2 });
{ "_id" : "116308/3857139", "_rev" : "3922675", "_oldRev" : 3857139 }
arango&gt; db.example.remove(a1);
JavaScript exception in file '(arango)' at 1,18: [ArangoError 1200: conflict: cannot remove document]
!db.example.remove(a1);
!                 ^
arango&gt; db.example.remove(a1, true);
true
arango&gt; db.example.document(a1);
JavaScript exception in file '(arango)' at 1,12: [ArangoError 1202: document not found: document not found]
!db.example.document(a1);
!           ^
</pre> 



<a name="1HandlingDocumentsRemoveByExample"></a>
 <tt> <tt>collection</tt>.removeByExample( <tt>example</tt>) </tt>

Removes all documents matching an example.

 <tt> <tt>collection</tt>.removeByExample( <tt>document</tt>,  <tt>waitForSync</tt>) </tt>

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document deletion operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 <tt> <tt>collection</tt>.removeByExample( <tt>document</tt>,  <tt>waitForSync</tt>,  <tt>limit</tt>) </tt>

The optional  <tt>limit</tt> parameter can be used to restrict the number of removals to the specified value. If  <tt>limit</tt> is specified but less than the number of documents in the collection, it is undefined which documents are removed.



<pre>arangod&gt; db.content.removeByExample({ "domain": "de.celler" })
</pre> 



<a name="1HandlingDocumentsReplaceByExample"></a>
 <tt> <tt>collection</tt>.replaceByExample( <tt>example</tt>,  <tt>newValue</tt>) </tt>

Replaces all documents matching an example with a new document body. The entire document body of each document matching the  <tt>example</tt> will be replaced with  <tt>newValue</tt>. The document meta-attributes such as <tt>_id</tt>, <tt>_key</tt>, <tt>_from</tt>, <tt>_to</tt> will not be replaced.

 <tt> <tt>collection</tt>.replaceByExample( <tt>document</tt>,  <tt>newValue</tt>,  <tt>waitForSync</tt>) </tt>

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document replacement operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 <tt> <tt>collection</tt>.replaceByExample( <tt>document</tt>,  <tt>newValue</tt>,  <tt>waitForSync</tt>,  <tt>limit</tt>) </tt>

The optional  <tt>limit</tt> parameter can be used to restrict the number of replacements to the specified value. If  <tt>limit</tt> is specified but less than the number of documents in the collection, it is undefined which documents are replaced.



<pre>arangod&gt; db.content.replaceByExample({ "domain": "de.celler" }, { "foo": "someValue }, false, 5)
</pre> 



<a name="1HandlingDocumentsUpdateByExample"></a>
 <tt> <tt>collection</tt>.updateByExample( <tt>example</tt>,  <tt>newValue</tt>) </tt>

Partially updates all documents matching an example with a new document body. Specific attributes in the document body of each document matching the  <tt>example</tt> will be updated with the values from  <tt>newValue</tt>. The document meta-attributes such as <tt>_id</tt>, <tt>_key</tt>, <tt>_from</tt>, <tt>_to</tt> cannot be updated.

 <tt> <tt>collection</tt>.updateByExample( <tt>document</tt>,  <tt>newValue</tt>,  <tt>keepNull</tt>,  <tt>waitForSync</tt>) </tt>

The optional  <tt>keepNull</tt> parameter can be used to modify the behavior when handling <tt>null</tt> values. Normally, <tt>null</tt> values are stored in the database. By setting the  <tt>keepNull</tt> parameter to <tt>false</tt>, this behavior can be changed so that all attributes in  <tt>data</tt> with <tt>null</tt> values will be removed from the target document.

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document replacement operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 <tt> <tt>collection</tt>.updateByExample( <tt>document</tt>,  <tt>newValue</tt>,  <tt>keepNull</tt>,  <tt>waitForSync</tt>,  <tt>limit</tt>) </tt>

The optional  <tt>limit</tt> parameter can be used to restrict the number of updates to the specified value. If  <tt>limit</tt> is specified but less than the number of documents in the collection, it is undefined which documents are updated.



<pre>arangod&gt; db.content.updateByExample({ "domain": "de.celler" }, { "foo": "someValue, "domain": null }, false)
</pre> 



<a name="1HandlingDocumentsDatabaseMethods"></a>

### Database Methods 

<a name="1HandlingDocumentsDbRead"></a>
 <tt> <tt>db</tt>._document( <tt>document</tt>) </tt>

The  <tt>document</tt> method finds a document given it's identifier. It returns the document. Note that the returned document contains two pseudo-attributes, namely <tt>_id</tt> and <tt>_rev</tt>. <tt>_id</tt> contains the document handle and <tt>_rev</tt> the revision of the document.

An error is thrown if there <tt>_rev</tt> does not longer match the current revision of the document.

 <tt> <tt>db</tt>._document( <tt>document-handle</tt>) </tt>

As before. Instead of document a  <tt>document-handle</tt> can be passed as first argument.



Returns the document:



    arango> db._document("1432124/3053939");
    { "_id" : "1432124/3053939", "_rev" : "3053939", "Hello" : "World" }
 



<a name="1HandlingDocumentsDbReplace"></a>
 <tt> <tt>db</tt>._replace( <tt>document</tt>,  <tt>data</tt>) </tt>

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

 <tt> <tt>db</tt>._replace( <tt>document</tt>,  <tt>data</tt>, true) </tt>

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

 <tt> <tt>db</tt>._replace( <tt>document</tt>,  <tt>data</tt>, true,  <tt>waitForSync</tt>) </tt>

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document replacement operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 <tt> <tt>db</tt>._replace( <tt>document-handle</tt>,  <tt>data</tt>) </tt>

As before. Instead of document a  <tt>document-handle</tt> can be passed as first argument.



Create and replace a document:



    arango> a1 = db.example.save({ a : 1 });
    { "_id" : "116308/1717678", "_rev" : "1717678" }
    arango> a2 = db._replace(a1, { a : 2 });
    { "_id" : "116308/1717678", "_rev" : "1783214", "_oldRev" : 1717678 }
    arango> a3 = db._replace(a1, { a : 3 });
    JavaScript exception in file '(arango)' at 1,9: [ArangoError 1200: conflict: cannot replace document]
    !a3 = db._replace(a1, { a : 3 });
    !        ^
    arango> a4 = db.example.replace(a1, { a : 4 }, true);
    { "_id" : "116308/1717678", "_rev" : "1848750", "_oldRev" : 1783214 }
 



<a name="1HandlingDocumentsDbUpdate"></a>
 <tt> <tt>db</tt>._update( <tt>document</tt>,  <tt>data</tt>,  <tt>overwrite</tt>,  <tt>keepNull</tt>,  <tt>waitForSync</tt>) </tt>

Updates an existing  <tt>document</tt>. The  <tt>document</tt> must be a document in the current collection. This document is then patched with the  <tt>data</tt> given as second argument. The optional  <tt>overwrite</tt> parameter can be used to control the behavior in case of version conflicts (see below). The optional  <tt>keepNull</tt> parameter can be used to modify the behavior when handling <tt>null</tt> values. Normally, <tt>null</tt> values are stored in the database. By setting the  <tt>keepNull</tt> parameter to <tt>false</tt>, this behavior can be changed so that all attributes in  <tt>data</tt> with <tt>null</tt> values will be removed from the target document.

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document update operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

 <tt> <tt>db</tt>._update( <tt>document</tt>,  <tt>data</tt>, true) </tt>

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

 <tt> <tt>db</tt>._update( <tt>document-handle</tt>,  <tt>data</tt>) </tt>

As before. Instead of document a  <tt>document-handle</tt> can be passed as first argument.



Create and update a document:



    arango> a1 = db.example.save({ a : 1 });
    { error : false, _id : "17170323/19660691", _rev : "19660691" }
    arango> a2 = db._update(a1, { b : 2 });
    { error : false, _id : "17170323/19660691", _rev : "19791763" }
    arango> a3 = db._update(a1, { c : 3 });
    JavaScript exception in file 'client/client.js' at 2364,13: [ArangoError 1200: precondition failed]
    !      throw new ArangoError(requestResult);
    !            ^
    arango> a4 = db.example.update(a1, { c : 3 }, true);
    { error : false, _id : "17170323/19660691", _rev : "19857299" }
 



<a name="1HandlingDocumentsDbRemove"></a>
 <tt> <tt>db</tt>._remove( <tt>document</tt>) </tt>

Removes a document. If there is revision mismatch, then an error is thrown.

 <tt> <tt>db</tt>._remove( <tt>document</tt>, true) </tt>

Removes a document. If there is revision mismatch, then mismatch is ignored and document is deleted. The function returns <tt>true</tt> if the document existed and was deleted. It returns <tt>false</tt>, if the document was already deleted.

 <tt> <tt>db</tt>._remove( <tt>document</tt>, true,  <tt>waitForSync</tt>) </tt>

The optional  <tt>waitForSync</tt> parameter can be used to force synchronisation of the document deletion operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  <tt>waitForSync</tt> parameter can be used to force synchronisation of just specific operations. To use this, set the  <tt>waitForSync</tt> parameter to <tt>true</tt>. If the  <tt>waitForSync</tt> parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  <tt>waitForSync</tt> parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 <tt> <tt>db</tt>._remove( <tt>document-handle</tt>,  <tt>data</tt>) </tt>

As before. Instead of document a  <tt>document-handle</tt> can be passed as first argument.



Remove a document:

<pre>arango&gt; a1 = db.example.save({ a : 1 });
{ "_id" : "116308/4214943", "_rev" : "4214943" }
arango&gt; db._remove(a1);
true
arango&gt; db._remove(a1);
JavaScript exception in file '(arango)' at 1,4: [ArangoError 1202: document not found: cannot remove document]
!db._remove(a1);
!   ^
arango&gt; db._remove(a1, true);
false
</pre>

Remove a document with a conflict:

<pre>arango&gt; a1 = db.example.save({ a : 1 });
{ "_id" : "116308/4042634", "_rev" : "4042634" }
arango&gt; a2 = db._replace(a1, { a : 2 });
{ "_id" : "116308/4042634", "_rev" : "4108170", "_oldRev" : 4042634 }
arango&gt; db._delete(a1);
JavaScript exception in file '(arango)' at 1,4: [ArangoError 1200: conflict: cannot delete document]
!db._delete(a1);
!   ^
arango&gt; db._delete(a1, true);
true
arango&gt; db._document(a1);
JavaScript exception in file '(arango)' at 1,4: [ArangoError 1202: document not found: document not found]
!db._document(a1);
!   ^
</pre> 

 


