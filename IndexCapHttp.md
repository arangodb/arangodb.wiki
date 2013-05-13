# Accessing Cap Constraints via Http

 <a href="HttpIndex">prev</a> | <a href="ImplementorManual">home</a> | <a href="IndexHashHttp">next</a> 
<ul><li><a href="IndexCapHttp">Accessing Cap Constraints via Http</a>
<ul><li><a href="IndexCapHttp#wiki-1IndexCapHttpEnsureCapConstraint">POST /_api/index</a> </li>
</ul>
</li>
</ul>


  <a name="1IndexCapHttpEnsureCapConstraint"></a>
 <tt>POST /_api/index</tt> - creates a cap constraint

 <tt>POST /_api/index?collection=<tt>collection-name</tt></tt>

Creates a cap constraint (<a href="IndexCap#wiki-1IndexCapIntro">Introduction to Cap Constraints</a>) for the collection <tt>collection-name</tt>, if it does not already exist. Expects an object containing the index details.


<ul><li><tt>type</tt>: must be equal to <tt>"cap"</tt>.</li>
</ul>



<ul><li><tt>size</tt>: The maximal number of documents for the collection.</li>
</ul>


Note that the cap constraint does not index particular attributes of the documents in a collection, but limits the number of documents in the collection to a maximum value. The cap constraint thus does not support attribute names specified in the <tt>fields</tt> attribute nor uniqueness of any kind via the <tt>unique</tt> attribute.

If the index does not already exist and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.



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
 

 


