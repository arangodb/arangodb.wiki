# HTTP Interface for AQL Queries

 <a href="HttpCursor">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpAqlFunctions">next</a> 


<ul><li><a href="HttpQuery">HTTP Interface for AQL Queries</a>
<ul><li><a href="HttpQuery#wiki-1HttpExplainPost">POST /_api/explain</a></li>
<li><a href="HttpQuery#wiki-1HttpQueryPost">POST /_api/query</a> </li>
</ul>
</li>
</ul>


 ArangoDB has an Http interface to syntactically validate AQL queries. Furthermore, it offers an Http interface to retrieve the execution plan for any valid AQL query.

Both functionalities do not actually execute the supplied AQL query, but only inspect it and return meta information about it.

<a name="1HttpExplainPost"></a>


 <tt>POST /_api/explain</tt> - explains a query

 <tt>POST /_api/explain</tt>

To explain how an AQL query would be executed on the server, the query string can be sent to the server via an HTTP POST request. The server will then validate the query and create an execution plan for it, but will not execute it.

The execution plan that is returned by the server can be used to estimate the probable performance of an AQL query. Though the actual performance will depend on many different factors, the execution plan normally can give some good hint on the amount of work the server needs to do in order to actually run the query.

The query string needs to be passed in the attribute <tt>query</tt> of a JSON object as the body of the POST request. If the query references any bind variables, these must also be passed in the attribute <tt>bindVars</tt>.

If the query is valid, the server will respond with <tt>HTTP 200</tt> and return a list of the individual query execution steps in the <tt>"plan"</tt> attribute of the response.

The server will respond with <tt>HTTP 400</tt> in case of a malformed request, or if the query contains a parse error. The body of the response will contain the error details embedded in a JSON object. Omitting bind variables if the query references any will result also result in an <tt>HTTP 400</tt> error.



Valid query:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/explain
    { "query" : "FOR u IN users FILTER u.id == @id LIMIT 2 RETURN u.name", "bindVars": { "id" : 3 } }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "plan": [
        { 
          "id" : 1, 
          "loopLevel" : 1, 
          "type" : "for", 
          "resultVariable" : "u", 
          "expression" : { 
            "type" : "collection", 
            "value" : "users", 
            "extra" : { 
              "accessType" : "all" 
            } 
          } 
        },
        { 
          "id" : 2, 
          "loopLevel" : 1, 
          "type" : "filter", 
          "expression" : { 
            "type" : "expression", 
            "value" : "u.id == 3" 
          } 
        },
        { 
          "id" : 3, 
          "loopLevel" : 1, 
          "type" : "limit", 
          "offset" : 0, 
          "count" : 2 
        },
        { 
          "id" : 4, 
          "loopLevel" : 1, 
          "type" : "limit", 
          "offset" : 0, 
          "count" : 2 
        },
        { 
          "id" : 5, 
          "loopLevel" : 1, 
          "type" : "return", 
          "expression" : { 
            "type" : "expression", 
            "value" : "u.name" 
          } 
        }
      ],
      "error": false,
      "code": 200
    }


Invalid query:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/explain
    { "query" : "FOR u IN users FILTER u.name == @name LIMIT 2 RETURN u.n" }
    
    HTTP/1.1 400 Bad Request
    content-type: application/json
    
    {
      "errorNum": 1551,
      "errorMessage": "no value specified for declared bind parameter 'name'",
      "error": true,
      "code": 400
    }


The data returned in the <tt>plan</tt> attribute of the result contains one element per AQL top-level statement (i.e. <tt>FOR</tt>, <tt>RETURN</tt>, <tt>FILTER</tt> etc.). If the query optimiser removed some unnecessary statements, the result might also contain less elements than there were top-level statements in the AQL query. The following example shows a query with a non-sensible filter condition that the optimiser has removed so that there are less top-level statements:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/explain
    { "query" : "FOR i IN [ 1, 2, 3 ] FILTER 1 == 2 RETURN i" } 
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "plan": [
        { 
          "id" : 1, 
          "loopLevel" : 0, 
          "type" : "return (empty)", 
          "expression" : { 
            "type" : "const list", 
            "value" : "[  ]" 
          } 
        }
      ],
      "error": false,
      "code": 200
    }


The top-level statements will appear in the result in the same order in which they have been used in the original query. Each result element has at most the following attributes:
<ul><li><tt>id</tt>: the row number of the top-level statement, starting at 1</li>
<li><tt>type</tt>: the type of the top-level statement (e.g. <tt>for</tt>, <tt>return</tt> ...)</li>
<li><tt>loopLevel</tt>: the nesting level of the top-level statement, starting at 1 Depending on the type of top-level statement, there might be other attributes providing additional information, for example, if and which indexed will be used. Many top-level statements will provide an <tt>expression</tt> attribute that contains data about the expression they operate on. This is true for <tt>FOR</tt>, <tt>FILTER</tt>, <tt>SORT</tt>, <tt>COLLECT</tt>, and <tt>RETURN</tt> statements. The <tt>expression</tt> attribute has the following sub-attributes:</li>
<li><tt>type</tt>: the type of the expression. Some possible values are:
<ul><li><tt>collection</tt>: an iteration over documents from a collection. The <tt>value</tt> attribute will then contain the collection name. The <tt>extra</tt> attribute will contain information about if and which index is used when accessing the documents from the collection. If no index is used, the <tt>accessType</tt> sub-attribute of the <tt>extra</tt> attribute will have the value <tt>all</tt>, otherwise it will be <tt>index</tt>.</li>
<li><tt>list</tt>: a list of dynamic values. The <tt>value</tt> attribute will contain the list elements.</li>
<li><tt>const list</tt>: a list of constant values. The <tt>value</tt> attribute will contain the list elements.</li>
<li><tt>reference</tt>: a reference to another variable. The <tt>value</tt> attribute will contain the name of the variable that is referenced.</li>
</ul>
</li>
</ul>


Please note that the structure of the explain result data might change in future versions of ArangoDB without further notice and without maintaining backwards compatibility. 

<a name="1HttpQueryPost"></a>


 <tt>POST /_api/query</tt> - parses a query

 <tt>POST /_api/query</tt>

To validate a query string without executing it, the query string can be passed to the server via an HTTP POST request.

These query string needs to be passed in the attribute <tt>query</tt> of a JSON object as the body of the POST request.

If the query is valid, the server will respond with <tt>HTTP 200</tt> and return the names of the bind parameters it found in the query (if any) in the <tt>"bindVars"</tt> attribute of the response.

The server will respond with <tt>HTTP 400</tt> in case of a malformed request, or if the query contains a parse error. The body of the response will contain the error details embedded in a JSON object.



Valid query:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/query
    { "query" : "FOR u IN users FILTER u.name == @name LIMIT 2 RETURN u.n" }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "error": false,
      "bindVars": [
        "name"
      ],
      "code": 200
    }


Invalid query:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/query
    { "query" : "FOR u IN users FILTER u.name = @name LIMIT 2 RETURN u.n" }
    
    HTTP/1.1 400 Bad Request
    content-type: application/json
    
    {
      "errorNum": 1501,
      "errorMessage": "parse error: %s: parse error: 1:29 syntax error, unexpected assignment near ' = @name LIMIT 2 RETURN u.n'",
      "error": true,
      "code": 400
    }
 


