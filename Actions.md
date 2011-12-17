# First Steps with Actions

Actions are small JavaScript functions which are used to compute the
result of a request. Normally, the function will use the request
parameter <em>collection</em> to locate a collection, compute the result
and return this result as JSON object.

Actions are defined in JaveScript files living in a directory called
\_ACTIONS under the database directory. The files must exists when the
server is started. You can use the <tt>action.directory</tt> to use a
different directory during startup.

Inside these files an action is defined using the function
<tt>defineAction</tt>. You need to provide a path, a function, and a
description of the parameters.

    defineAction("pagination",
      function (req, res) {
        var result = req.collection.all();

        queryResult(req, res, result);
       },
       {
         parameters : {
           collection : "collection",
           blocksize : "number",
           page : "number"
         }
       }
    );

This will define a new action accessible under
<tt>/_action/pagination</tt>, with three parameters
<em>collection</em>, <em>blocksize</em>, and <em>page</em>. The action
function is called with two parameters <tt>req</tt> and <tt>res</tt>.
The variable <tt>req</tt> contains the request parameters. The result is
stored in the variable <em>res</em>.

The function <tt>queryResult</tt> is predefined. It expects three
parameters, the request, the response, and a result set. The function
<tt>queryResult</tt> uses the parameters <em>blocksize</em> and
<em>page</em> to paginate the result.

    > curl -X GET --dump - \'http://localhost:8529/_action/pagination?collection=examples&blocksize=5\'
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 509

    {
      "total" : 37,
      "count" : 5,
      "offset" : 0, 
      "blocksize" : 5,
      "page" : 0,
      "documents" : [
        { "age" : 2, "name" : "Name2", "_id" : "9496015:11126645" },
        { "age" : 8, "name" : "Name8", "_id" : "9496015:11519861" },
        { "age" : 6, "name" : "Name6", "_id" : "9496015:11388789" },
        { "age" : 30, "name" : "Meier", "_id" : "9496015:10733429" },
        { "age" : 25, "name" : "Name25", "_id" : "9496015:12633973" }
      ]
    }

The result contains the <tt>total</tt> number of documents, the number
of documents is returned in <tt>count</tt>, it also contains the
<em>offset</em>, the <em>blocksize</em>, the current <em>page</em>, and
the <em>documents</em>.

There is an alternative function <tt>queryReferences</tt>, which will
only return the document references, not the whole document.

    defineAction("pagination/id",
      function (req, res) {
        var result = req.collection.all();

        queryReferences(req, res, result);
       },
       {
         parameters : {
           collection : "collection",
           blocksize : "number",
           page : "number"
         }
       }
    );

You can then use the rest interface to extract the documents.

    > curl -X GET --dump - \'http://localhost:8529/_action/pagination/id?collection=examples&blocksize=5\'
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 509

    {
      "total" : 37,
      "count" : 5,
      "offset" : 0, 
      "blocksize" : 5,
      "page" : 0,
      "references" : [
        "9496015:11126645",
        "9496015:11519861",
        "9496015:11388789",
        "9496015:10733429",
        "9496015:12633973"
      ]
    }

    > curl -X GET --dump - \'http://localhost:8529/_document/9496015:11126645\'
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "11126645"
    content-length: 70

    {
      "age" : 2,
      "name" : "Name2",
      "_id" : "9496015:11126645"
    }

Next steps: learn more about

<ul><li>
<a href="DefineAction">Defining an Action</a>
</li><li>
<a href="ActionsQueryBuilding">Query Building Functions for Actions</a>
</li><li>
<a href="DefineSystemAction">Defining a System Action</a>
</li></ul>





