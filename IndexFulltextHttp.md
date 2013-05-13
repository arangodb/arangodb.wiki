# Accessing Fulltext Indexes via Http

 <a href="IndexGeoHttp">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpTransactions">next</a> 
<ul><li><a href="IndexFulltextHttp">Accessing Fulltext Indexes via Http</a>
<ul><li><a href="IndexFulltextHttp#wiki-1IndexFulltextHttpEnsureFulltextIndex">POST /_api/index</a></li>
<li><a href="IndexFulltextHttp#wiki-1IndexFulltextHttpFulltext">PUT /_api/simple/fulltext</a> </li>
</ul>
</li>
</ul>


  If a fulltext index exists, then <a href="HttpSimple#wiki-1HttpSimpleFulltext">/_api/simple/fulltext</a> will use this index to execute the specified fulltext query.

<a name="1IndexFulltextHttpEnsureFulltextIndex"></a>
 <tt>POST /_api/index</tt> - creates a fulltext index

 <tt>POST /_api/index?collection=<tt>collection-name</tt></tt>

Creates a fulltext index for the collection <tt>collection-name</tt>, if it does not already exist. The call expects an object containing the index details.


<ul><li><tt>type</tt>: must be equal to <tt>"fulltext"</tt>.</li>
</ul>



<ul><li><tt>fields</tt>: A list of attribute names. Currently, the list is limited to exactly one attribute, so the value of <tt>fields</tt> should look like this for example: <tt>[ "text" ]</tt>.</li>
</ul>



<ul><li><tt>minLength</tt>: Minimum character length of words to index. Will default to a server-defined value if unspecified. It is thus recommended to set this value explicitly when creating the index.</li>
</ul>


If the index does not already exist and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.



Creating a fulltext index:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=109061392
    { "type" : "fulltext", "fields" : [ "text" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "text"
      ],
      "id": "109061392/1748352392",
      "type": "fulltext",
      "isNewlyCreated": true,
      "error": false
    }
 



<a name="1IndexFulltextHttpFulltext"></a>
 <tt>PUT /_api/simple/fulltext</tt> - executes simple query "fulltext"

 <tt>PUT /_api/simple/fulltext</tt>

This will find all documents from the collection that match the fulltext query specified in <tt>query</tt>.

In order to use the <tt>fulltext</tt> operator, a fulltext index must be defined for the collection and the specified attribute.

The call expects a JSON hash array as body with the following attributes:


<ul><li><tt>collection</tt>: The name of the collection to query.</li>
</ul>



<ul><li><tt>attribute</tt>: The attribute that contains the texts.</li>
</ul>



<ul><li><tt>query</tt>: The fulltext query.</li>
</ul>



<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li>
</ul>



<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li>
</ul>



<ul><li><tt>index</tt>: If given, the identifier of the fulltext-index to use. (optional)</li>
</ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> for details.





    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/fulltext
    { "collection" : "2076584128", "attribute" : "text", "query" : "word" }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        {
          "_id": "2076584128/2082744512",
          "text" : "this text contains a word",
          "_rev": "2082744512"
        },
        {
          "_id": "2076584128/2082089152",
          "text" : "this text also contains a word",
          "loc": [ 0, 10 ],
          "_rev": "2082089152"
        }
      ],
      "code": 201,
      "hasMore": false,
      "count": 2,
      "error": false
    }
 

 


