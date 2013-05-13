# Module "actions"

 <a href="JSModuleGraph">prev</a> | <a href="RefManual">home</a> | <a href="jsUnity">next</a> 
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsBasics">Basics </a>
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsGetErrorMessage">actions.getErrorMessage</a></li>
</ul>
</li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsHTTP">Standard HTTP Result Generators </a>
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsResultOk">actions.resultOK</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultBad">actions.resultBad</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultNotFound">actions.resultNotFound</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultUnsupported">actions.resultUnsupported</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultError">actions.resultError</a></li>
</ul>
</li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsArangoDB">ArangoDB Result Generators </a>
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsCollectionNotFound">actions.collectionNotFound</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsIndexNotFound">actions.indexNotFound</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultException">actions.resultException</a> </li>
</ul>
</li>
</ul>


  The action module provides the infrastructure for defining HTTP actions.

<a name="1JSModuleActionsBasics"></a>

## Basics 

<a name="1JSModuleActionsGetErrorMessage"></a>
 <tt>actions.getErrorMessage(<tt>code</tt>) </tt>

Returns the error message for an error code. 



<a name="1JSModuleActionsHTTP"></a>

## Standard HTTP Result Generators 

<a name="1JSModuleActionsResultOk"></a>
 <tt>actions.resultOk(<tt>req</tt>,  <tt>res</tt>,  <tt>code</tt>,  <tt>result</tt>,  <tt>headers</tt> </tt>)}

The function defines a response.  <tt>code</tt> is the status code to return.  <tt>result</tt> is the result object, which will be returned as JSON object in the body. <tt>headers</tt> is an array of headers to returned. The function adds the attribute <tt>error</tt> with value <tt>false</tt> and <tt>code</tt> with value  <tt>code</tt> to the  <tt>result</tt>. 



<a name="1JSModuleActionsResultBad"></a>
 <tt>actions.resultBad(<tt>req</tt>,  <tt>res</tt>,  <tt>error-code</tt>,  <tt>msg</tt>,  <tt>headers</tt>) </tt>

The function generates an error response. 



<a name="1JSModuleActionsResultNotFound"></a>
 <tt>actions.resultNotFound(<tt>req</tt>,  <tt>res</tt>,  <tt>code</tt>,  <tt>msg</tt>,  <tt>headers</tt>) </tt>

The function generates an error response. 



<a name="1JSModuleActionsResultUnsupported"></a>
 <tt>actions.resultUnsupported(<tt>req</tt>,  <tt>res</tt>,  <tt>headers</tt>) </tt>

The function generates an error response. 



<a name="1JSModuleActionsResultError"></a>
 <tt>actions.resultError(<tt>req</tt>,  <tt>res</tt>,  <tt>code</tt>,  <tt>errorNum</tt>,  <tt>errorMessage</tt>,  <tt>headers</tt>,  <tt>keyvals</tt>) </tt>

The function generates an error response. The response body is an array with an attribute <tt>errorMessage</tt> containing the error message  <tt>errorMessage</tt>, <tt>error</tt> containing <tt>true</tt>, <tt>code</tt> containing  <tt>code</tt>, <tt>errorNum</tt> containing  <tt>errorNum</tt>, and <tt>errorMessage</tt> containing the error message  <tt>errorMessage</tt>.  <tt>keyvals</tt> are mixed into the result. 



<a name="1JSModuleActionsArangoDB"></a>

## ArangoDB Result Generators 

<a name="1JSModuleActionsCollectionNotFound"></a>
 <tt>actions.collectionNotFound(<tt>req</tt>,  <tt>res</tt>,  <tt>collection</tt>,  <tt>headers</tt>) </tt>

The function generates an error response. 



<a name="1JSModuleActionsIndexNotFound"></a>
 <tt>actions.collectionNotFound(<tt>req</tt>,  <tt>res</tt>,  <tt>collection</tt>,  <tt>index</tt>,  <tt>headers</tt>) </tt>

The function generates an error response. 



<a name="1JSModuleActionsResultException"></a>
 <tt>actions.resultException(<tt>req</tt>,  <tt>res</tt>,  <tt>err</tt>,  <tt>headers</tt>) </tt>

The function generates an error response. 

 


