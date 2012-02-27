# Lightweight HTTP Interface

The AvocadoDB has a REST interface for accessing the resources. It also
provides a lightweight HTTP interface to execute actions. Actions are
small JavaScript functions which encapsulate business logic.

Each resource has an identifier, which allows to access the given
resource.

<ul><li>
collection: A collection can be referenced using the collection
identifier or the collection name.
</li><li>
document: A document can be referenced using the collection identifier
and the document identifier. Alternativly you can use a document
reference which is a string of the form
"collection-identifier:document-identifier".
</li><li>
index: An index can be referenced using the index identifier.
</li><li>
revision: Each document has a unique document identifier. However, it is
possible to update documents. In this case the document identifier stays
the same. Each new revision of such a document gets a new revision
number.
</li><li>
etag: A revision of a document has an etag.
</li></ul>


Next steps: learn more about

<ul><li>
the <a href="RestDocument">REST Interface for Documents</a>
</li></ul>


Advanced Topics: learn more about

<ul><li>
<a href="Actions">First Steps with Actions</a>
</li></ul>






