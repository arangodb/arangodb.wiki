# Fulltext indexes

<a href="IndexGeo.html">prev</a> | <a href="DbaManual.html">home</a> | <a href="IndexHash.html">next</a>


<ul><li><a href="IndexFulltext">Fulltext indexes</a>
<ul><li><a href="IndexFulltext#wiki-1IndexFulltextIntro">Fulltext Indexes </a></li>
<li><a href="IndexFulltext#wiki-1IndexFulltextShell">Accessing Fulltext Indexes from the Shell </a>
<ul><li><a href="IndexFulltext#wiki-1IndexFulltextShellEnsureFulltextIndex">collection.ensureFulltextIndex</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


 

<a name="1IndexFulltextIntro"></a>

## Fulltext Indexes 

This is an introduction to ArangoDB's fulltext indexes.

It is possible to define a fulltext index on one textual attribute of a collection of documents. The fulltext index can then be used to efficiently find exact words or prefixes of words contained in these documents.

<a name="1IndexFulltextShell"></a>

## Accessing Fulltext Indexes from the Shell 

<a name="1IndexFulltextShellEnsureFulltextIndex"></a>


  ensureFulltextIndex(  field  ,  minWordLength    

Creates a fulltext index on all documents on attribute  field  . All documents, which do not have the attribute  field   or that have a non-textual value inside their  field   attribute are ignored.

The minimum length of words that are indexed can be specified with the   minWordLength   parameter. Words shorter than  minWordLength   characters will not be indexed.  minWordLength   has a default value of 2, but this value might be changed in future versions of ArangoDB. It is thus recommended to explicitly specify this value

In case that the index was successfully created, the index identifier is returned.



    arangod> db.emails.ensureFulltextIndex("body");
    { "id" : "emails/42725508", "unique" : false, "type" : "fulltext", "fields" : ["body"], "isNewlyCreated" : true }
 


