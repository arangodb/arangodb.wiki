# Accessing Skip-List Indexes via Http

 <a href="IndexHashHttp">prev</a> | <a href="ImplementorManual">home</a> | <a href="IndexGeoHttp">next</a> 
<ul><li><a href="IndexSkiplistHttp">Accessing Skip-List Indexes via Http</a>
<ul><li><a href="IndexSkiplistHttp#wiki-1IndexSkiplistHttpEnsureSkiplist">POST /_api/index</a></li>
<li><a href="IndexSkiplistHttp#wiki-1IndexSkiplistHttpRange">PUT /_api/simple/range</a> </li>
</ul>
</li>
</ul>


  If a suitable skip-list index exists, then <a href="HttpSimple#wiki-1HttpSimpleRange">/_api/simple/range</a> will use this index to execute a range query.

<a name="1IndexSkiplistHttpEnsureSkiplist"></a>
 <tt>POST /_api/index</tt> - creates a hash index

 <tt>POST /_api/index?collection=<tt>collection-name</tt> </tt>

Creates a skip-list index for the collection  <tt>collection-name</tt>, if it does not already exist. The call expects an object containing the index details.


<ul><li><tt>type</tt>: must be equal to <tt>"skiplist"</tt>.</li>
</ul>



<ul><li><tt>fields</tt>: A list of attribute paths.</li>
</ul>



<ul><li><tt>unique</tt>: If <tt>true</tt>, then create a unique index.</li>
</ul>


If the index does not already exist and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the  <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.

If the collection already contains documents and you try to create a unique skip-list index in such a way that there are documents violating the uniqueness, then a <tt>HTTP 400</tt> is returned.



Creating a skiplist:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=109061392
    { "type" : "skiplist", "unique" : false, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "109061392/173166777",
      "type": "skiplist",
      "isNewlyCreated": true,
      "unique": false,
      "error": false
    }
 



<a name="1IndexSkiplistHttpRange"></a>
 <tt>PUT /_api/simple/range</tt> - executes simple range query

 <tt>PUT /_api/simple/range</tt>

This will find all documents within a given range. You must declare a skip-list index on the attribute in order to be able to use a range query.

The call expects a JSON hash array as body with the following attributes:


<ul><li><tt>collection</tt>: The name of the collection to query.</li>
</ul>



<ul><li><tt>attribute</tt>: The attribute path to check.</li>
</ul>



<ul><li><tt>left</tt>: The lower bound.</li>
</ul>



<ul><li><tt>right</tt>: The upper bound.</li>
</ul>



<ul><li><tt>closed</tt>: If true, use interval including <tt>left</tt> and <tt>right</tt>, otherwise exclude <tt>right</tt>, but include <tt>left</tt>.</li>
</ul>



<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li>
</ul>



<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li>
</ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> for details.





    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/range
    { "collection" : "6328369086", "attribute" : "i", "left" : 2, "right" : 4 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "result": [
        { "_id": "6328369086/6329876414", "i": 2, "_rev": "6329876414" },
        { "_id": "6328369086/6329941950", "i": 3, "_rev": "6329941950" }
      ],
      "count": 2,
      "hasMore": false,
      "error": false
    }
 

 


