# Accessing Cap Constraints via Http

<ul><li><a href="IndexCapHttp">Accessing Cap Constraints via Http</a> <ul><li><a href="IndexCapHttp#wiki-1IndexCapHttpEnsureCapConstraint">POST /_api/index</a> </li></ul>
</li></ul>


  <a name="1IndexCapHttpEnsureCapConstraint"></a>
 XMLMISSING POST /_api/index XMLMISSING creates a cap constraint XMLMISSING 

 XMLMISSING POST /_api/index?collection= XMLMISSING collection-identifier XMLMISSING  XMLMISSING 

Creates a cap constraint for the collection  XMLMISSING collection-identifier XMLMISSING , if it does not already exist. Expects an object containing the index details.

<ul><li><tt>type</tt>: must be equal to <tt>"cap"</tt>.</li></ul>


<ul><li><tt>size</tt>: The maximal size of documents.</li></ul>


If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the  XMLMISSING collection-identifier XMLMISSING  is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.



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
 

 


