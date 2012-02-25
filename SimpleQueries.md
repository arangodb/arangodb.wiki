# Simple Queries

<hr>


<hr>



Simple queries can be used if the query condition is very simple, i. e.,
a document reference, all documents, a query-by-example, or a simple geo
query. Simple queries can be sorted and restricted.

<a name="1SimpleQueryDocument"></a>
<b>document(<em>document-identifier</em>)</b>

The <tt>document</tt> operator finds a document given it's identifier.
It returns the document. Undefined is returned if the document
identifier is not valid.

    avocado> id = db.examples.save({ Hallo : "World" });
    "148759:5437094"

    avocado> db.examples.document(id);
    { "Hallo" : "World", "_id" : "148759:5437094" }

<hr>







