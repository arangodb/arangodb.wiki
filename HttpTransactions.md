# HTTP Interface for Transactions

 <a href="IndexFulltextHttp">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpGraph">next</a> 
<ul><li><a href="HttpTransactions">HTTP Interface for Transactions</a>
<ul><li><a href="HttpTransactions#wiki-1HttpTransactionsIntro">Transactions </a></li>
<li><a href="HttpTransactions#wiki-1HttpTransactionsHttp">Executing Transactions via HTTP </a>
<ul><li><a href="HttpTransactions#wiki-1HttpTransactionsPost">POST /_api/transactions</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HttpTransactionsIntro"></a>

## Transactions 

ArangoDB's transactions are executed on the server. Transactions can be initiated by clients by sending the transaction description for execution to the server.

Transactions in ArangoDB do not offer seperate <tt>BEGIN</tt>, <tt>COMMIT</tt> and <tt>ROLLBACK</tt> operations as they are available in many other database products. Instead, ArangoDB transactions are described by a Javascript function, and the code inside the Javascript function will then be executed transactionally. At the end of the function, the transaction is automatically committed, and all changes done by the transaction will be persisted. If an exception is thrown during transaction execution, all operations performed in the transaction are rolled back.

For a more detailed description of how transactions work in ArangoDB please refer to <a href="Transactions">Transactions</a>.

<a name="1HttpTransactionsHttp"></a>

## Executing Transactions via HTTP 

<a name="1HttpTransactionsPost"></a>
 <tt>POST /_api/transaction</tt> - executes a transaction

 <tt>POST /_api/transaction</tt>

The transaction description must be passed in the body of the POST request.

The following attributes must be specified inside the JSON object:


<ul><li><tt>collections</tt>: contains the list of collections to be used in the transaction (mandatory). <tt>collections</tt> must be a JSON array that can have the optional sub-attributes <tt>read</tt> and <tt>write</tt>. <tt>read</tt> and <tt>write</tt> must each be either lists of collections names or strings with a single collection name.</li>
</ul>



<ul><li><tt>action</tt>: the actual transaction operations to be executed, in the form of stringified Javascript code. The code will be executed on server side, with late binding. It is thus critical that the code specified in <tt>action</tt> properly sets up all the variables it needs. If the code specified in <tt>action</tt> ends with a return statement, the value returned will also be returned by the REST API in the <tt>result</tt> attribute if the transaction committed successfully.</li>
</ul>


The following optional attributes may also be specified in the request:


<ul><li><tt>waitForSync</tt>: an optional boolean flag that, if set, will force the transaction to write all data to disk before returning.</li>
</ul>



<ul><li><tt>lockTimeout</tt>: an optional numeric value that can be used to set a timeout for waiting on collection locks. If not specified, a default value will be used. Setting <tt>lockTimeout</tt> to <tt>0</tt> will make ArangoDB not time out waiting for a lock.</li>
</ul>



<ul><li><tt>params</tt>: optional arguments passed to <tt>action</tt>.</li>
</ul>


If the transaction is fully executed and committed on the server, <tt>HTTP 200</tt> will be returned. Additionally, the return value of the code defined in <tt>action</tt> will be returned in the <tt>result</tt> attribute.

For successfully committed transactions, the returned JSON object has the following properties:


<ul><li><tt>error</tt>: boolean flag to indicate if an error occurred (<tt>false</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>



<ul><li><tt>result</tt>: the return value of the transaction</li>
</ul>


If the transaction specification is either missing or malformed, the server will respond with <tt>HTTP 400</tt>.

The body of the response will then contain a JSON object with additional error details. The object has the following attributes:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>true</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>



<ul><li><tt>errorNum</tt>: the server error number</li>
</ul>



<ul><li><tt>errorMessage</tt>: a descriptive error message</li>
</ul>


If a transaction fails to commit, either by an exception thrown in the <tt>action</tt> code, or by an internal error, the server will respond with an error.

Exceptions thrown by users will make the server respond with a return code of <tt>HTTP 500</tt>. Any other errors will be returned with any of the return codes <tt>HTTP 400</tt>, <tt>HTTP 409</tt>, or <tt>HTTP 500</tt>.



Executing a transaction on a single collection:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/transaction
    { "collections" : { "write" : "users" }, "action" : "function () { var users = require(\"internal\").db.users; users.save({ _key: \"hello\" }); return users.count(); }" }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    { "result" : 1, "error" : false, "code" : 200 }


Executing a transaction using multiple collections:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/transaction
    { "collections" : { "write" : [ "users", "logins" ] }, "action" : "function () { var users = require(\"internal\").db.users; var logins = require(\"internal\").db.logins; users.save({ }); logins.save({ }); return \"worked!\"; }" }
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    { "result" : "worked!", "error" : false, "code" : 200 }


Aborting a transaction due to an internal error:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/transaction
    { "collections" : { "write" : [ "users" ] }, "action" : "function () { var users = require(\"internal\").db.users; users.save({ _key: \"abc\" }); users.save({ _key: \"abc\" }); }" }
    
    HTTP/1.1 400 Bad Request
    content-type: application/json; charset=utf-8
    
    { "error" : true, "code" : 400, "errorNum" : 1210, "errorMessage" : "cannot save document: unique constraint violated" } 


Aborting a transaction by throwing an exception:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/transaction
    { "collections" : { "read" : "users" }, "action" : "function () { throw \"doh!\"; }" }
    
    HTTP/1.1 500 Internal Error
    content-type: application/json; charset=utf-8
    
    { "error" : true, "code" : 500, "errorNum" : 500, "errorMessage" : "doh!" }
 

 


