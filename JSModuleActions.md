# Module "actions"

 <a href="JSModuleGraph">prev</a> | <a href="RefManual">home</a> | <a href="JSModuleInternal">next</a> 
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsBasics">Basics </a>
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsDefineHttp">actions.defineHttp</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultError">actions.resultError</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsGetErrorMessage">actions.getErrorMessage</a></li>
</ul>
</li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsHTTP">Standard HTTP Result Generators </a>
<ul><li><a href="JSModuleActions#wiki-1JSModuleActionsResultOk">actions.resultOK</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultBad">actions.resultBad</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultNotFound">actions.resultNotFound</a></li>
<li><a href="JSModuleActions#wiki-1JSModuleActionsResultUnsupported">actions.resultUnsupported</a></li>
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

<a name="1JSModuleActionsDefineHttp"></a>
 <tt>actions.defineHttp(<tt>options</tt>) </tt>

Defines a new action. The  <tt>options</tt> are as follows:

 <tt>options.url</tt>

The URL, which can be used to access the action. This path might contain slashes. Note that this action will also be called, if a url is given such that  <tt>options.url</tt> is a prefix of the given url and no longer definition matches.

 <tt>options.prefix</tt>

If <tt>false</tt>, then only use the action for exact matches. The default is <tt>true</tt>.

 <tt>options.context</tt>

The context to which this actions belongs. Possible values are "admin", "monitoring", "api", and "user". All contexts apart from "user" are reserved for system actions and are database independent. All actions except "user" and "api" are executed in a different worker queue than the normal queue for clients. The "api" actions are used by the client api to communicate with the ArangoDB server. Both the "api" and "user" actions are using the same worker queue.

It is possible to specify a list of contexts, in case an actions belongs to more than one context.

Note that the url for "user" actions is automatically prefixed with <tt>_action</tt>. This applies to all specified contexts. For example, if the context contains "admin" and "user" and the url is <tt>hallo</tt>, then the action is accessible under <tt>/_action/hallo</tt> - even for the admin context.

 <tt>options.callback</tt>( <tt>request</tt>,  <tt>response</tt>)

The request argument contains a description of the request. A request parameter <tt>foo</tt> is accessible as <tt>request.parametrs.foo</tt>. A request header <tt>bar</tt> is accessible as <tt>request.headers.bar</tt>. Assume that the action is defined for the url <tt>/foo/bar</tt> and the request url is <tt>/foo/bar/hugo/egon</tt>. Then the suffix parts <tt>[ "hugon", "egon" ]</tt> are availible in <tt>request.suffix</tt>.

The callback must define fill the  <tt>response</tt>.


<ul><li><tt> <tt>response</tt>.responseCode</tt>: the response code</li>
<li><tt> <tt>response</tt>.contentType</tt>: the content type of the response</li>
<li><tt> <tt>response</tt>.body</tt>: the body of the response</li>
</ul>


You can use the functions  <tt>ResultOk</tt> and  <tt>ResultError</tt> to easily generate a response.

 <tt>options.parameters</tt>

Normally the parameters are passed to the callback as strings. You can use the  <tt>options</tt>, to force a converstion of the parameter to


<ul><li><tt>"collection"</tt> </li>
<li><tt>"collection-identifier"</tt> </li>
<li><tt>"collection-name"</tt> </li>
<li><tt>"number"</tt> </li>
<li><tt>"string"</tt> </li>
</ul>




<a name="1JSModuleActionsResultError"></a>
 <tt>actions.resultError(<tt>req</tt>,  <tt>res</tt>,  <tt>code</tt>,  <tt>errorNum</tt>,  <tt>errorMessage</tt>,  <tt>headers</tt>,  <tt>keyvals</tt>) </tt>

The function generates an error response. The response body is an array with an attribute <tt>errorMessage</tt> containing the error message  <tt>errorMessage</tt>, <tt>error</tt> containing <tt>true</tt>, <tt>code</tt> containing  <tt>code</tt>, <tt>errorNum</tt> containing  <tt>errorNum</tt>, and <tt>errorMessage</tt> containing the error message  <tt>errorMessage</tt>.  <tt>keyvals</tt> are mixed into the result. 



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

 


