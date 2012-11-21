# Handling Documents

This is an introduction to ArangoDB's interface for documents and how handle documents from the JavaScript shell <tt>arangosh</tt>. For other languages see the corresponding language API.

<ul><li><a href="ShellDocument">Handling Documents</a> <ul><li><a href="ShellDocument#wiki-1ShellDocumentIntro">Documents, Identifiers, Handles</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentResource">Address and ETag of an Document</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentShell">Working with Documents</a> <ul><li><a href="ShellDocument#wiki-1ShellDocumentCollectionMethods">Collection Methods</a> <ul><li><a href="ShellDocument#wiki-1ShellDocumentRead">collection.document</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentCreate">collection.save</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentReplace">collection.replace</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentUpdate">collection.update</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentDelete">collection.remove</a> </li></ul>
</li><li><a href="ShellDocument#wiki-1ShellDocumentDatabaseMethods">Database Methods</a> <ul><li><a href="ShellDocument#wiki-1ShellDocumentDbRead">db._document</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentDbReplace">db._replace</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentDbUpdate">db._update</a> </li><li><a href="ShellDocument#wiki-1ShellDocumentDbDelete">db._remove</a> </li></ul>
</li></ul>


  </li></ul>
</li></ul>


  

<a name="1ShellDocumentIntro"></a>

## Documents, Identifiers, Handles

 XMLMISSING Document XMLMISSING : Documents in ArangoDB are JSON objects. These objects can be nested (to any depth) and may contains lists. Each document is uniquely identified by its document handle. 



For example:

    {
      "_id" : "1234567/2345678",
      "_rev" : "3456789",
      "firstName" : "Hugo",
      "lastName" : "Schlonz",
      "address" : {
        "street" : "Strasse 1",
        "city" : "Hier"
      },
      "hobbies" : [
        "swimming",
        "biking",
        "programming"
      ]
    }


All documents contain two special fields, the document handle in <tt>_id</tt> and the etag aka document revision in <tt>_rev</tt>.

 XMLMISSING Document Handle XMLMISSING : A document handle uniquely identifies a document in the database. It is a string and consists of a collection identifier and a document identifier separated by <tt>/</tt>. 



 XMLMISSING Document Identifier XMLMISSING : A document identifier identifies a document in a given collection. It is an integer and is unique within the collection of the document. Currently, ArangoDB uses 64bit unsigned integers for document identifiers but this is an implementation detail that clients should not rely on. Additionally, as this datatype is not portable to all client languages, clients should rather use strings to store document identifiers locally. 



 XMLMISSING Document Revision XMLMISSING : As ArangoDB supports MVCC, documents can exist in more than one revision. The document revision is the MVCC token used to identify a particular revision of a document. It is an integer and unique within the list of document revision for a single document. Earlier revisions of a document have smaller numbers. Document revisions can be used to conditionally update, replace or delete documents in the database. In order to find a particular revision of a document, you need the document handle and the document revision.

ArangoDB currently uses 64bit unsigned integer values for document revisions. As this datatype is not portable to all client languages, clients should rather use strings to store document revision ids locally. 



 XMLMISSING Document Etag XMLMISSING : The document revision enclosed in double quotes. The revision is returned by several HTTP API methods in the <tt>Etag</tt> HTTP header. 



<a name="1ShellDocumentResource"></a>

## Address and ETag of an Document

All documents in ArangoDB have a document handle. This handle uniquely defines a document and is managed by ArangoDB. The interface allows you to access the documents of a collection as:

<tt>db. XMLMISSING collection XMLMISSING .documet( XMLMISSING document-handle XMLMISSING )</tt>

For example: Assume that the document handle, which is stored in the <tt>_id</tt> field of the document, is <tt>7254820/362549736</tt> and the document lives in a collection named  XMLMISSING demo XMLMISSING , then that document can be accessed as:

<tt>db.demo.document("7254820/362549736")</tt>

Because the document handle is unique within the database, you can leave out the  XMLMISSING collection XMLMISSING  and use the shortcut:

<tt>db._document("7254820/362549736")</tt>

Each document also has a document revision or etag with is returned in the <tt>_rev</tt> field when requesting a document.

<a name="1ShellDocumentShell"></a>

## Working with Documents

<a name="1ShellDocumentCollectionMethods"></a>

### Collection Methods

<a name="1ShellDocumentRead"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .document( XMLMISSING document XMLMISSING ) XMLMISSING 

The  XMLMISSING document XMLMISSING  method finds a document given it's identifier. It returns the document. Note that the returned document contains two pseudo-attributes, namely <tt>_id</tt> and <tt>_rev</tt>. <tt>_id</tt> contains the document-handle and <tt>_rev</tt> the revision of the document.

An error is thrown if there <tt>_rev</tt> does not longer match the current revision of the document.

An error is thrown if the document does not exist.

The document must be part of the  XMLMISSING collection XMLMISSING ; otherwise, an error is thrown.

 XMLMISSING  XMLMISSING collection XMLMISSING .document( XMLMISSING document-handle XMLMISSING ) XMLMISSING 

As before. Instead of document a  XMLMISSING document-handle XMLMISSING  can be passed as first argument.



Returns the document for a document-handle:

    arango> db.example.document("1432124/2873916");
    { "_id" : "1432124/2873916", "_rev" : 2873916, "Hallo" : "World" }


An error is raised if the document is unknown:

    arango> db.example.document("1432124/123456");
    JavaScript exception in file '(arango)' at 1,12:
      [ArangoError 1202: document not found: document not found]
    !db.example.document("1432124/123456");
    !           ^


An error is raised if the handle is invalid:

    arango> db.example.document("12345");
    JavaScript exception in file '(arango)' at 1,12:
      [ArangoError 10: bad parameter: <document-idenifier> must be a document identifier]
    !db.example.document("12345");
    !           ^
 



<a name="1ShellDocumentCreate"></a>
This function makes the distinction between document and edge collections and dispatches the request to the collection's specialised save function 



<a name="1ShellDocumentReplace"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .replace( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

Replaces an existing  XMLMISSING document XMLMISSING . The  XMLMISSING document XMLMISSING  must be a document in the current collection. This document is then replaced with the  XMLMISSING data XMLMISSING  given as second argument.

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

 XMLMISSING  XMLMISSING collection XMLMISSING .replace( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING , true) XMLMISSING 

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

 XMLMISSING  XMLMISSING collection XMLMISSING .replace( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING , true,  XMLMISSING waitForSync XMLMISSING ) XMLMISSING 

The optional  XMLMISSING waitForSync XMLMISSING  parameter can be used to force synchronisation of the document replacement operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 XMLMISSING  XMLMISSING collection XMLMISSING .replace( XMLMISSING document-handle XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

As before. Instead of document a  XMLMISSING document-handle XMLMISSING  can be passed as first argument.



Create and update a document:

    arango> a1 = db.example.save({ a : 1 });
    { "_id" : "1432124/3903044", "_rev" : 3903044 }
    arango> a2 = db.example.replace(a1, { a : 2 });
    { "_id" : "1432124/3903044", "_rev" : 3968580, "_oldRev" : 3903044 }
    arango> a3 = db.example.replace(a1, { a : 3 });
    JavaScript exception in file '(arango)' at 1,17: [ArangoError 1200: conflict: cannot replace document]
    !a3 = db.example.replace(a1, { a : 3 })
    !                ^
    arango> a4 = db.example.replace(a1, { a : 4 }, true);
    { "_id" : "1432124/3903044", "_rev" : 4034116, "_oldRev" : 3968580 }


Use a document handle:

    arango> a5 = db.example.replace("1432124/3903044", { a : 5 });
    { "_id" : "1432124/3903044", "_rev" : 4099652, "_oldRev" : 4034116 }
 



<a name="1ShellDocumentUpdate"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .update( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING ,  XMLMISSING overwrite XMLMISSING ,  XMLMISSING keepNull XMLMISSING ,  XMLMISSING waitForSync XMLMISSING ) XMLMISSING 

Updates an existing  XMLMISSING document XMLMISSING . The  XMLMISSING document XMLMISSING  must be a document in the current collection. This document is then patched with the  XMLMISSING data XMLMISSING  given as second argument. The optional  XMLMISSING overwrite XMLMISSING  parameter can be used to control the behavior in case of version conflicts (see below). The optional  XMLMISSING keepNull XMLMISSING  parameter can be used to modify the behavior when handling <tt>null</tt> values. Normally, <tt>null</tt> values are stored in the database. By setting the  XMLMISSING keepNull XMLMISSING  parameter to <tt>false</tt>, this behavior can be changed so that all attributes in  XMLMISSING data XMLMISSING  with <tt>null</tt> values will be removed from the target document.

The optional  XMLMISSING waitForSync XMLMISSING  parameter can be used to force synchronisation of the document update operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

 XMLMISSING  XMLMISSING collection XMLMISSING .update( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING , true) XMLMISSING 

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

 XMLMISSING  XMLMISSING collection XMLMISSING .update( XMLMISSING document-handle XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

As before. Instead of document a  XMLMISSING document-handle XMLMISSING  can be passed as first argument.



Create and update a document:

    arango> a1 = db.example.save({"a" : 1});
    { error : false, _id : "17170323/18612115", _rev : 18612115 }
    arango> a2 = db.example.update(a1, {"b" : 2, "c" : 3});
    { error : false, _id : "17170323/18612115", _rev : 18874259 }
    arango> a3 = db.example.update(a1, {"d" : 4});
    JavaScript exception in file 'client/client.js' at 1876,7: [ArangoError 1200: precondition failed]
    !      throw new ArangoError(requestResult);
    !      ^
    arango> a4 = db.example.update(a2, {"e" : 5, "f" : 6 });
    { error : false, _id : "17170323/18612115", _rev : 19267475 }
    arango> db.example.document(a4);
    { a : 1, b : 2, c : 3, e : 5, f : 6, _id : "17170323/18612115", _rev : 19267475 }
    
    arango> a5 = db.example.update(a4, {"a" : 1, c : 9, e : 42 });
    { error : false, _id : "17170323/18612115", _rev : 19333011 }
    arango> db.example.document(a5);
    { a : 1, b : 2, c : 9, e : 42, f : 6, _id : "17170323/18612115", _rev : 19333011 }


Use a document handle:

    arango> a6 = db.example.update("17170323/18612115", { "x" : 1, "y" : 2 });
    { error : false, _id : "17170323/18612115", _rev : 19595155 }


Use the keepNull parameter to remove attributes with null values:

    arango> db.example.save({"a" : 1});
    { error : false, _id : "17170323/19988371", _rev : 19988371 }
    arango> db.example.update("17170323/19988371", { "b" : null, "c" : null, "d" : 3 });
    { error : false, _id : "17170323/19988371", _rev : 20119443 }
    arango> db.example.document("17170323/19988371");
    { b : null, c : null, a : 1, d : 3, _id : "17170323/19988371", _rev : 20119443 }
    
    arango> db.example.update("17170323/19988371", { "a" : null }, false, false);
    { error : false, _id : "17170323/19988371", _rev : 20250515 }
    arango> db.example.document("17170323/19988371");
    { b : null, c : null, d : 3, _id : "17170323/19988371", _rev : 20250515 }
    arango> db.example.update("17170323/19988371", { "b" : null, "c": null, "d": null }, false, false);
    { error : false, _id : "17170323/19988371", _rev : 20381587 }
    arango> db.example.document("17170323/19988371");
    { _id : "17170323/19988371", _rev : 20381587 }


Patching array values:

    arango> db.example.save({"a" : { "one" : 1, "two" : 2, "three" : 3 }, "b" : { }});
    { error : false, _id : "17170323/20774803", _rev : 20774803 }
    arango> db.example.update("17170323/20774803", {"a" : { "four" : 4 }, "b" : { "b1" : 1 }});
    { error : false, _id : "17170323/20774803", _rev : 21168019 }
    arango> db.example.document("17170323/20774803");
    { a : { one : 1, two : 2, three : 3, four : 4 }, b : { b1 : 1 }, _id : "17170323/20774803", _rev : 21168019 }
    
    arango> db.example.update("17170323/20774803", {"a" : { "one" : null }, "b" : null }, false, false);
    { error : false, _id : "17170323/20774803", _rev : 21364627 }
    arango> db.example.document("17170323/20774803");
    { a : { two : 2, three : 3, four : 4 }, _id : "17170323/20774803", _rev : 21364627 }
 



<a name="1ShellDocumentDelete"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .remove( XMLMISSING document XMLMISSING ) XMLMISSING 

Deletes a document. If there is revision mismatch, then an error is thrown.

 XMLMISSING  XMLMISSING collection XMLMISSING .remove( XMLMISSING document XMLMISSING , true) XMLMISSING 

Deletes a document. If there is revision mismatch, then mismatch is ignored and document is deleted. The function returns <tt>true</tt> if the document existed and was deleted. It returns <tt>false</tt>, if the document was already deleted.

 XMLMISSING  XMLMISSING collection XMLMISSING .remove( XMLMISSING document XMLMISSING , true,  XMLMISSING waitForSync XMLMISSING ) XMLMISSING 

The optional  XMLMISSING waitForSync XMLMISSING  parameter can be used to force synchronisation of the document deletion operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 XMLMISSING  XMLMISSING collection XMLMISSING .remove( XMLMISSING document-handle XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

As before. Instead of document a  XMLMISSING document-handle XMLMISSING  can be passed as first argument.



Delete a document:

    arango> a1 = db.example.save({ a : 1 });
    { "_id" : "116308/3449537", "_rev" : 3449537 }
    arango> db.example.document(a1);
    { "_id" : "116308/3449537", "_rev" : 3449537, "a" : 1 }
    arango> db.example.delete(a1);
    true
    arango> db.example.document(a1);
    JavaScript exception in file '(arango)' at 1,12: [ArangoError 1202: document not found: document not found]
    !db.example.document(a1);
    !           ^


Delete a document with a conflict:

    arango> a1 = db.example.save({ a : 1 });
    { "_id" : "116308/3857139", "_rev" : 3857139 }
    arango> a2 = db.example.replace(a1, { a : 2 });
    { "_id" : "116308/3857139", "_rev" : 3922675, "_oldRev" : 3857139 }
    arango> db.example.delete(a1);
    JavaScript exception in file '(arango)' at 1,18: [ArangoError 1200: conflict: cannot delete document]
    !db.example.delete(a1);
    !                 ^
    arango> db.example.delete(a1, true);
    true
    arango> db.example.document(a1);
    JavaScript exception in file '(arango)' at 1,12: [ArangoError 1202: document not found: document not found]
    !db.example.document(a1);
    !           ^
 



<a name="1ShellDocumentDatabaseMethods"></a>

### Database Methods

<a name="1ShellDocumentDbRead"></a>
 XMLMISSING  XMLMISSING db XMLMISSING ._document( XMLMISSING document XMLMISSING ) XMLMISSING 

The  XMLMISSING document XMLMISSING  method finds a document given it's identifier. It returns the document. Note that the returned document contains two pseudo-attributes, namely <tt>_id</tt> and <tt>_rev</tt>. <tt>_id</tt> contains the document handle and <tt>_rev</tt> the revision of the document.

An error is thrown if there <tt>_rev</tt> does not longer match the current revision of the document.

 XMLMISSING  XMLMISSING db XMLMISSING ._document( XMLMISSING document-handle XMLMISSING ) XMLMISSING 

As before. Instead of document a  XMLMISSING document-handle XMLMISSING  can be passed as first argument.



Returns the document:

    arango> db._document("1432124/3053939");
    { "_id" : "1432124/3053939", "_rev" : 3053939, "Hallo" : "World" }
 



<a name="1ShellDocumentDbReplace"></a>
 XMLMISSING  XMLMISSING db XMLMISSING ._replace( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

 XMLMISSING  XMLMISSING db XMLMISSING ._replace( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING , true) XMLMISSING 

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

 XMLMISSING  XMLMISSING db XMLMISSING ._replace( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING , true,  XMLMISSING waitForSync XMLMISSING ) XMLMISSING 

The optional  XMLMISSING waitForSync XMLMISSING  parameter can be used to force synchronisation of the document replacement operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 XMLMISSING  XMLMISSING db XMLMISSING ._replace( XMLMISSING document-handle XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

As before. Instead of document a  XMLMISSING document-handle XMLMISSING  can be passed as first argument.



Create and replace a document:

    arango> a1 = db.example.save({ a : 1 });
    { "_id" : "116308/1717678", "_rev" : 1717678 }
    arango> a2 = db._replace(a1, { a : 2 });
    { "_id" : "116308/1717678", "_rev" : 1783214, "_oldRev" : 1717678 }
    arango> a3 = db._replace(a1, { a : 3 });
    JavaScript exception in file '(arango)' at 1,9: [ArangoError 1200: conflict: cannot replace document]
    !a3 = db._replace(a1, { a : 3 });
    !        ^
    arango> a4 = db.example.replace(a1, { a : 4 }, true);
    { "_id" : "116308/1717678", "_rev" : 1848750, "_oldRev" : 1783214 }
 



<a name="1ShellDocumentDbUpdate"></a>
 XMLMISSING  XMLMISSING db XMLMISSING ._update( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING ,  XMLMISSING overwrite XMLMISSING ,  XMLMISSING keepNull XMLMISSING ,  XMLMISSING waitForSync XMLMISSING ) XMLMISSING 

Updates an existing  XMLMISSING document XMLMISSING . The  XMLMISSING document XMLMISSING  must be a document in the current collection. This document is then patched with the  XMLMISSING data XMLMISSING  given as second argument. The optional  XMLMISSING overwrite XMLMISSING  parameter can be used to control the behavior in case of version conflicts (see below). The optional  XMLMISSING keepNull XMLMISSING  parameter can be used to modify the behavior when handling <tt>null</tt> values. Normally, <tt>null</tt> values are stored in the database. By setting the  XMLMISSING keepNull XMLMISSING  parameter to <tt>false</tt>, this behavior can be changed so that all attributes in  XMLMISSING data XMLMISSING  with <tt>null</tt> values will be removed from the target document.

The optional  XMLMISSING waitForSync XMLMISSING  parameter can be used to force synchronisation of the document update operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

 XMLMISSING  XMLMISSING db XMLMISSING ._update( XMLMISSING document XMLMISSING ,  XMLMISSING data XMLMISSING , true) XMLMISSING 

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

 XMLMISSING  XMLMISSING db XMLMISSING ._update( XMLMISSING document-handle XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

As before. Instead of document a  XMLMISSING document-handle XMLMISSING  can be passed as first argument.



Create and update a document:

    arango> a1 = db.example.save({ a : 1 });
    { error : false, _id : "17170323/19660691", _rev : 19660691 }
    arango> a2 = db._update(a1, { b : 2 });
    { error : false, _id : "17170323/19660691", _rev : 19791763 }
    arango> a3 = db._update(a1, { c : 3 });
    JavaScript exception in file 'client/client.js' at 2364,13: [ArangoError 1200: precondition failed]
    !      throw new ArangoError(requestResult);
    !            ^
    arango> a4 = db.example.update(a1, { c : 3 }, true);
    { error : false, _id : "17170323/19660691", _rev : 19857299 }
 



<a name="1ShellDocumentDbDelete"></a>
 XMLMISSING  XMLMISSING db XMLMISSING ._remove( XMLMISSING document XMLMISSING ) XMLMISSING 

Deletes a document. If there is revision mismatch, then an error is thrown.

 XMLMISSING  XMLMISSING db XMLMISSING ._remove( XMLMISSING document XMLMISSING , true) XMLMISSING 

Deletes a document. If there is revision mismatch, then mismatch is ignored and document is deleted. The function returns <tt>true</tt> if the document existed and was deleted. It returns <tt>false</tt>, if the document was already deleted.

 XMLMISSING  XMLMISSING db XMLMISSING ._remove( XMLMISSING document XMLMISSING , true,  XMLMISSING waitForSync XMLMISSING ) XMLMISSING 

The optional  XMLMISSING waitForSync XMLMISSING  parameter can be used to force synchronisation of the document deletion operation to disk even in case that the <tt>waitForSync</tt> flag had been disabled for the entire collection. Thus, the  XMLMISSING waitForSync XMLMISSING  URL parameter can be used to force synchronisation of just specific operations. To use this, set the  XMLMISSING waitForSync XMLMISSING  parameter to <tt>true</tt>. If the  XMLMISSING waitForSync XMLMISSING  parameter is not specified or set to <tt>false</tt>, then the collection's default <tt>waitForSync</tt> behavior is applied. The  XMLMISSING waitForSync XMLMISSING  URL parameter cannot be used to disable synchronisation for collections that have a default <tt>waitForSync</tt> value of <tt>true</tt>.

 XMLMISSING  XMLMISSING db XMLMISSING ._remove( XMLMISSING document-handle XMLMISSING ,  XMLMISSING data XMLMISSING ) XMLMISSING 

As before. Instead of document a  XMLMISSING document-handle XMLMISSING  can be passed as first argument.



Delete a document:

    arango> a1 = db.example.save({ a : 1 });
    { "_id" : "116308/4214943", "_rev" : 4214943 }
    arango> db._delete(a1);
    true
    arango> db._delete(a1);
    JavaScript exception in file '(arango)' at 1,4: [ArangoError 1202: document not found: cannot delete document]
    !db._delete(a1);
    !   ^
    arango> db._delete(a1, true);
    false


Delete a document with a conflict:

    arango> a1 = db.example.save({ a : 1 });
    { "_id" : "116308/4042634", "_rev" : 4042634 }
    arango> a2 = db._replace(a1, { a : 2 });
    { "_id" : "116308/4042634", "_rev" : 4108170, "_oldRev" : 4042634 }
    arango> db._delete(a1);
    JavaScript exception in file '(arango)' at 1,4: [ArangoError 1200: conflict: cannot delete document]
    !db._delete(a1);
    !   ^
    arango> db._delete(a1, true);
    true
    arango> db._document(a1);
    JavaScript exception in file '(arango)' at 1,4: [ArangoError 1202: document not found: document not found]
    !db._document(a1);
    !   ^
 

 


