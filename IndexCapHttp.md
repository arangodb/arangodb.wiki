# Accessing Cap Constraints via Http

<hr>

<ul><li><a href="IndexCapHttp">Accessing Cap Constraints via Http</a> <ul><li><a href="IndexCapHttp#wiki-1IndexCapHttpEnsureCapConstraint">POST /_api/index</a> </li></ul>
</li></ul>


 <hr>

 <a name="1IndexCapHttpEnsureCapConstraint"></a>
    <hr><em>POST /_api/index</em> (creates a cap constraint)<hr><br>  
 <tt><b>POST /_api/index?collection=<em>collection-identifier</em></b></tt>

Creates a cap constraint for the collection <em>collection-identifier</em>, if it does not already exist. Expects an object containing the index details.

<ul><li><tt>type</tt>: must be equal to <tt>"cap"</tt>.</li></ul>


<ul><li><tt>size</tt>: The maximal size of documents.</li></ul>


If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.

<b>Examples</b>



Creating a cap collection

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=1786279
    { "type" : "cap", "size" : 10 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "size": 10,
      "code": 201,
      "id": "1786279/2769319",
      "type": "cap",
      "isNewlyCreated": true,
      "error": false
    }
 

 


