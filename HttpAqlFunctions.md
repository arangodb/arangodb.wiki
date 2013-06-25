# HTTP Interface for AQL User Functions Management

 <a href="HttpQuery">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpSimple">next</a> 
<ul><li><a href="HttpAqlFunctions">HTTP Interface for AQL User Functions Management</a>
<ul><li><a href="HttpAqlFunctions#wiki-1HttpAqlFunctionsIntro">AQL User Functions Management </a>
<ul><li><a href="HttpAqlFunctions#wiki-1HttpAqlFunctionsSave">POST /_api/aqlfunction</a></li>
<li><a href="HttpAqlFunctions#wiki-1HttpAqlFunctionsRemove">DELETE /_api/aqlfunction/functionname</a></li>
<li><a href="HttpAqlFunctions#wiki-1HttpAqlFunctionsList">GET /_api/aqlfunction</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HttpAqlFunctionsIntro"></a>

## AQL User Functions Management 

This is an introduction to ArangoDB's Http interface for managing AQL user functions. AQL user functions are a means to extend the functionality of ArangoDB's query language (AQL) with user-defined Javascript code.

For an overview of how AQL user functions work, please refer to <a href="ExtendingAql">Extending AQL with User Functions</a>.

The Http interface provides an API for adding, deleting, and listing previously registered AQL user functions.

All user functions managed through this interface will be stored in the system collection <tt>_aqlfunctions</tt>. Documents in this collection should not be accessed directly, but only via the dedicated interfaces.

<a name="1HttpAqlFunctionsSave"></a>
 <tt>POST /_api/aqlfunction</tt> - creates or replaces an AQL user function

 <tt>POST /_api/aqlfunction</tt>

The following data need to be passed in a JSON representation in the body of the POST request:


<ul><li><tt>name</tt>: the fully qualified name of the user functions.</li>
</ul>



<ul><li><tt>code</tt>: a string representation of the function body.</li>
</ul>



<ul><li><tt>isDeterministic</tt>: an optional boolean value to indicate that the function results are fully deterministic (function return value solely depends on the input value and return value is the same for repeated calls with same input). The <tt>isDeterministic</tt> attribute is currently not used but may be used later for optimisations.</li>
</ul>


If the function can be registered by the server, the server will respond with <tt>HTTP 201</tt>. If the function already existed and was replaced by the call, the server will respond with <tt>HTTP 200</tt>.

In case of success, the returned JSON object has the following properties:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>false</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>


If the JSON representation is malformed or mandatory data is missing from the request, the server will respond with <tt>HTTP 400</tt>.

The body of the response will contain a JSON object with additional error details. The object has the following attributes:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>true</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>



<ul><li><tt>errorNum</tt>: the server error number</li>
</ul>



<ul><li><tt>errorMessage</tt>: a descriptive error message</li>
</ul>






    > curl --data @- -X POST --dump - http://localhost:8529/_api/aqlfunction
    { "name" : "myfunctions:temperature:celsiustofahrenheit, "code" : "function (celsius) { return celsius * 1.8 + 32; }" }
    
    HTTP/1.1 201 Created
    content-type: application/json; charset=utf-8
    
    {
      "error" : false,
      "code" : 201
    }
 



<a name="1HttpAqlFunctionsRemove"></a>
 <tt>DELETE /_api/aqlfunction</tt> - remove an existing AQL user function

 <tt>DELETE /_api/aqlfunction/<tt>name</tt></tt>



group (string,optional) If set to <tt>true</tt>, then the function name provided in <tt>name</tt> is treated as a namespace prefix, and all functions in the specified namespace will be deleted.

If set to <tt>false</tt>, the function name provided in <tt>name</tt> must be fully qualified, including any namespaces.



Removes an existing AQL user function, identified by <tt>name</tt>.

If the function can be removed by the server, the server will respond with <tt>HTTP 200</tt>.

In case of success, the returned JSON object has the following properties:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>false</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>


If the JSON representation is malformed or mandatory data is missing from the request, the server will respond with <tt>HTTP 400</tt>. If the specified user does not exist, the server will respond with <tt>HTTP 404</tt>.

The body of the response will contain a JSON object with additional error details. The object has the following attributes:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>true</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>



<ul><li><tt>errorNum</tt>: the server error number</li>
</ul>



<ul><li><tt>errorMessage</tt>: a descriptive error message </li>
</ul>




<a name="1HttpAqlFunctionsList"></a>
 <tt>GET /_api/aqlfunction</tt> - returns registered AQL user functions

 <tt>GET /_api/aqlfunction</tt>

Returns all registered AQL user functions.

 <tt>GET /_api/aqlfunction?namespace=<tt>namespace</tt></tt>

Returns all registered AQL user functions from namespace <tt>namespace</tt>.

The call will return a JSON list with all user functions found. Each user function will at least have the following attributes:


<ul><li><tt>name</tt>: The fully qualified name of the user function</li>
</ul>



<ul><li><tt>code</tt>: A string representation of the function body </li>
</ul>


 


