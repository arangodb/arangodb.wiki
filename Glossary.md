<tt><b>Collection Identifier</b></tt>: A collection identifier
identifies a collection in a database. It is an integer and is unique
within the database.

<hr>




Documents in AvocadoDB are JSON objects. The objects can be nested to
any depth and can contains lists, for example:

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

All documents contain two special fields, the document handle in
<tt>_id</tt> and the document revision in <tt>_rev</tt>.

<hr>




<tt><b>Document Handle</b></tt>: A document handle uniquely identifies a
document in the database. It is a string and consists of a collection
identifier and a document identifier separated by <tt>/</tt>.

<hr>




GlossaryDocumentIdentifier <tt><b>Document Revision</b></tt>: As
AvocaodDB supports MVCC, documents can exist in more than one revision.
The document revision is the MVCC token used to identify a particular
revision of a document. It is an integer and unique within the list of
document revision for a single document. Earlier revision of a document
have smaller numbers. In order to find a particular revision of a
document, you need the document handle and the document revision.

<hr>










