# Accessing Hash Indexes via Http

If a suitable hash index exists, then <a href="HttpSimple#wiki-1HttpSimpleByExample">/_api/simple/by-example</a> will use this index to execute the query-by-example.

<hr>

<ul><li><a href="IndexHashHttp">Accessing Hash Indexes via Http</a> <ul><li><a href="IndexHashHttp#wiki-1IndexHashHttpEnsureUniqueConstraint">POST /_api/index</a> </li></ul>
</li></ul>



<hr>

 <a name="1IndexHashHttpEnsureUniqueConstraint"></a>
 <hr>

<em>POST /_api/index</em> (creates a hash index)<hr>



<b>POST /_api/index?collection=<em>collection-identifier</em></b>

Creates a hash index for the collection <em>collection-identifier</em>, if it does not already exist. The call expects an object containing the index details.

<ul><li><tt>type</tt>: must be equal to <tt>"hash"</tt>.</li></ul>


<ul><li><tt>fields</tt>: A list of attribute paths.</li></ul>


<ul><li><tt>unique</tt>: If <tt>true</tt>, then create a unique index.</li></ul>


If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.

If the collection already contains documents and you try to create a unique hash index in such a way that there are documents violating the uniqueness, then a <tt>HTTP 400</tt> is returned.

<b>Examples</b>



Creating an unique constraint:

    &gt; curl --data @- -X POST --dump - http://localhost:8529/_api/index/102901008
    { "type" : "hash", "unique" : true, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "167137465/168054969",
      "type": "hash",
      "isNewlyCreated": true,
      "unique": true,
      "error": false
    }


Creating a hash index:

    &gt; curl --data @- -X POST --dump - http://localhost:8529/_api/index/105981200
    { "type" : "hash", "unique" : false, "fields" : [ "a", "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "a",
        "b"
      ],
      "id": "169693369/171069625",
      "type": "hash",
      "isNewlyCreated": true,
      "unique": false,
      "error": false
    }
 


 


