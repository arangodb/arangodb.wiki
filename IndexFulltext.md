# Fulltext indexes

 <a href="IndexGeo">prev</a> | <a href="DbaManual">home</a> | <a href="IndexHash">next</a> 
<ul><li><a href="IndexFulltext">Fulltext indexes</a>
<ul><li><a href="IndexFulltext#wiki-1IndexFulltextIntro">Introduction to Fulltext Indexes</a></li>
<li><a href="IndexFulltext#wiki-1IndexFulltextShell">Accessing Fulltext Indexes from the Shell</a>
<ul><li><a href="IndexFulltext#wiki-1IndexFulltextShellEnsureFulltextIndex">collection.ensureFulltextIndex</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1IndexFulltextIntro"></a>

## Introduction to Fulltext Indexes

This is an introduction to ArangoDB's fulltext indexes.

It is possible to define a fulltext index on one textual attribute of a collection of documents. The fulltext index can then be used to efficiently find exact words or prefixes of words contained in these documents.

<a name="1IndexFulltextShell"></a>

## Accessing Fulltext Indexes from the Shell

<a name="1IndexFulltextShellEnsureFulltextIndex"></a>
 <tt>ensureFulltextIndex(<tt>field</tt>,  <tt>minWordLength</tt> </tt>

Creates a fulltext index on all documents on attribute  <tt>field</tt>. All documents, which do not have the attribute  <tt>field</tt> or that have a non-textual value inside their  <tt>field</tt> attribute are ignored.

The minimum length of words that are indexed can be specified with the  <tt>minWordLength</tt> parameter. Words shorter than  <tt>minWordLength</tt> characters will not be indexed.  <tt>minWordLength</tt> has a default value of 2, but this value might be changed in future versions of ArangoDB. It is thus recommended to explicitly specify this value

In case that the index was successfully created, the index identifier is returned.



    arangod> db.emails.ensureFulltextIndex("body");
    { "id" : "emails/42725508", "unique" : false, "type" : "fulltext", "fields" : ["body"], "isNewlyCreated" : true }
 

 


