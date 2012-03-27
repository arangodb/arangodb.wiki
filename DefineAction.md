# Defining an Action

Actions are user defined functions and are stored in JavaScript files in a directory called <tt>_ACTIONS</tt> under the database directory. System action are predefined actions used by the server. They are stored in system wide directory.

<hr>

 <ol><li><a href="DefineAction#wiki-1DefineActionDefineAction">defineAction</a> </li><li><a href="DefineAction#wiki-1DefineActionDefineSystemAction">defineSystemAction</a> </li><li><a href="DefineAction#wiki-1DefineActionActionResult">actionResult</a> </li><li><a href="DefineAction#wiki-1DefineActionActionError">actionError</a> </li><li><a href="DefineAction#wiki-1DefineActionQueryResult">queryResult</a> </li><li><a href="DefineAction#wiki-1DefineActionQueryReferences">queryReferences</a> </li></ol>



 <hr>



<a name="1DefineActionDefineAction"></a>
<b>defineSystemAction(<em>name</em>, <em>queue</em>, <em>callback</em>, <em>parameter</em>)</b>

Possible queues are:<ul><li>"CLIENT"</li><li>"SYSTEM"</li><li>"MONITORING" </li></ul>





<a name="1DefineActionDefineSystemAction"></a>
 copydetails JS_DefineSystemAction

<a name="1DefineActionActionResult"></a>
<b>actionResult(<em>req</em>, <em>res</em>, <em>code</em>, <em>result</em>, <em>headers</em>)</b>

The functions defines a response. <em>code</em> is the status code to return. <em>result</em> is the result object, which will be returned as JSON object in the body. <tt>headers</tt> is an array of headers to returned. 




<a name="1DefineActionActionError"></a>
<b>actionError(<em>req</em>, <em>res</em>, <em>errorMessage</em>)</b>

The functions generates an error response. The status code is 500 and the returned object is an array with an attribute <tt>error</tt> containing the error message <em>errorMessage</em>. 




<a name="1DefineActionQueryResult"></a>
 copydetails JSF_queryResult

<a name="1DefineActionQueryReferences"></a>
 copydetails JSF_queryReferences 


