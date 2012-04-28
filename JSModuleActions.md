# Module "actions"

The action module provides the infrastructure for defining HTTP actions.

<hr>

 <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsDefineHttp">defineHttp</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionResult">actionResult</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionResultOK">actionResultOK</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionResultError">actionResultError</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionResultUnsupported">actionResultUnsupported</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionError">actionError</a> </li></ol>


<ol><li><a href="JSModuleActions#wiki-1JSModuleActionsBasics">Basics</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsDefineHttp">actions.defineHttp</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultError">actions.resultError</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsGetErrorMessage">actions.getErrorMessage</a> </li></ol>
</li><li><a href="JSModuleActions#wiki-1JSModuleActionsHTTP">Standard HTTP Result Generators</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsResultOk">actions.resultOK</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultBad">actions.resultBad</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultNotFound">actions.resultNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultUnsupported">actions.resultUnsupported</a> </li></ol>
</li><li><a href="JSModuleActions#wiki-1JSModuleActionsAvocadoDB">AvocadoDB Result Generators</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsCollectionNotFound">actions.collectionNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsIndexNotFound">actions.indexNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultException">actions.resultException</a> </li></ol>
</li></ol>



 <hr>



<a name="1JSModuleActionsDefineHttp"></a>
<b>defineHttp(<em>options</em>)</b>

Defines a new action. The <em>options</em> are as follows:

<em>options.url</em>

The URL, which can be used to access the action. This path might contain slashes. Note that this action will also be call, if a url is given such that <em>options.url</em> is a prefix of the given url and no longer definition matches.

<em>options.context</em>

The context to which this actions belongs. Possible values are "admin", "monitoring", "api", and "user". All contexts apart from "user" are reserved for system actions and are database independent. All actions except "user" and "api" are executed in a different worker queue than the normal queue for clients. The "api" actions are used by the client api to communicate with the AvocadoDB server. Both the "api" and "user" actions are using the same worker queue.

It is possible to specify a list of contexts, in case an actions belongs to more than one context.

Note that the url for "user" actions is automatically prefixed with <tt>_action</tt>. This applies to all specified contexts. For example, if the context contains "admin" and "user" and the url is <tt>hallo</tt>, then the action is accessible under <tt>/_action/hallo</tt> - even for the admin context.

<em>options.callback</em>(<em>request</em>, <em>response</em>)

The request argument contains a description of the request. A request parameter <tt>foo</tt> is accessible as <tt>request.parametrs.foo</tt>. A request header <tt>bar</tt> is accessible as <tt>request.headers.bar</tt>. Assume that the action is defined for the url "/foo/bar" and the request url is "/foo/bar/hugo/egon". Then the suffix parts <tt>[ "hugon", "egon" ]</tt> are availible in <tt>request.suffix</tt>.

The callback must define fill the <em>response</em>.

<ul><li><tt><em>response</em>.responseCode</tt>: the response code</li><li><tt><em>response</em>.contentType</tt>: the content type of the response</li><li><tt><em>response</em>.body</tt>: the body of the response</li></ul>


You can use the functions <tt>actionResult</tt> and <tt>actionError</tt> to easily generate a response.

<em>options.parameters</em>

Normally the paramaters are passed to the callback as strings. You can use the <em>options</em>, to force a converstion of the parameter to

<ul><li><tt>"collection"</tt> </li><li><tt>"collection-identifier"</tt> </li><li><tt>"number"</tt> </li><li><tt>"string"</tt> </li></ul>



 <hr>



<a name="1JSModuleActionsActionResult"></a>
<b>actionResult(<em>req</em>, <em>res</em>, <em>code</em>, <em>result</em>, <em>headers</em>)</b>

The functions defines a response. <em>code</em> is the status code to return. <em>result</em> is the result object, which will be returned as JSON object in the body. <tt>headers</tt> is an array of headers to returned. 


 <hr>



<a name="1JSModuleActionsActionResultOK"></a>
 <tt><b>actionResultOK(<em>req</em>, <em>res</em>, <em>code</em>, <em>result</em>, <em>headers</em></b></tt>)}

Works like <tt>actionResult</tt> but adds the attribute <tt>error</tt> with value <tt>false</tt> and <tt>code</tt> with value <em>code</em> to the <em>result</em>. 


 <hr>



<a name="1JSModuleActionsActionResultError"></a>
<b>actionResultError(<em>req</em>, <em>res</em>, <em>code</em>, <em>errorNum</em>, <em>errorMessage</em>, <em>headers</em>)</b>

The functions generates an error response. The response body is an array with an attribute <tt>errorMessage</tt> containing the error message <em>errorMessage</em>, <tt>error</tt> containing <tt>true</tt>, <tt>code</tt> containing <em>code</em>, <tt>errorNum</tt> containing <em>errorNum</em>, and $LIT{errorMessage} containing the error message <em>errorMessage</em>. 


 <hr>



<a name="1JSModuleActionsActionResultUnsupported"></a>
<b>actionResultUnsupported(<em>req</em>, <em>res</em>, <em>headers</em>)</b>

The functions generates an error response. 


 <hr>



<a name="1JSModuleActionsActionError"></a>
<b>actionError(<em>req</em>, <em>res</em>, <em>errorMessage</em>)</b>

The functions generates an error response. The status code is 500 and the returned object is an array with an attribute <tt>error</tt> containing the error message <em>errorMessage</em>. 




The action module provides the infrastructure for defining HTTP actions.

<hr>

 <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsDefineHttp">defineHttp</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionResult">actionResult</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionResultOK">actionResultOK</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionResultError">actionResultError</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionResultUnsupported">actionResultUnsupported</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsActionError">actionError</a> </li></ol>


<ol><li><a href="JSModuleActions#wiki-1JSModuleActionsBasics">Basics</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsDefineHttp">actions.defineHttp</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultError">actions.resultError</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsGetErrorMessage">actions.getErrorMessage</a> </li></ol>
</li><li><a href="JSModuleActions#wiki-1JSModuleActionsHTTP">Standard HTTP Result Generators</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsResultOk">actions.resultOK</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultBad">actions.resultBad</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultNotFound">actions.resultNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultUnsupported">actions.resultUnsupported</a> </li></ol>
</li><li><a href="JSModuleActions#wiki-1JSModuleActionsAvocadoDB">AvocadoDB Result Generators</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsCollectionNotFound">actions.collectionNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsIndexNotFound">actions.indexNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultException">actions.resultException</a> </li></ol>
</li></ol>



 <hr>



<a name="1JSModuleActionsBasics"></a>

## Basics

<a name="1JSModuleActionsDefineHttp"></a>
<b>actions.defineHttp(<em>options</em>)</b>

Defines a new action. The <em>options</em> are as follows:

<em>options.url</em>

The URL, which can be used to access the action. This path might contain slashes. Note that this action will also be called, if a url is given such that <em>options.url</em> is a prefix of the given url and no longer definition matches.

<em>options.context</em>

The context to which this actions belongs. Possible values are "admin", "monitoring", "api", and "user". All contexts apart from "user" are reserved for system actions and are database independent. All actions except "user" and "api" are executed in a different worker queue than the normal queue for clients. The "api" actions are used by the client api to communicate with the AvocadoDB server. Both the "api" and "user" actions are using the same worker queue.

It is possible to specify a list of contexts, in case an actions belongs to more than one context.

Note that the url for "user" actions is automatically prefixed with <tt>_action</tt>. This applies to all specified contexts. For example, if the context contains "admin" and "user" and the url is <tt>hallo</tt>, then the action is accessible under <tt>/_action/hallo</tt> - even for the admin context.

<em>options.callback</em>(<em>request</em>, <em>response</em>)

The request argument contains a description of the request. A request parameter <tt>foo</tt> is accessible as <tt>request.parametrs.foo</tt>. A request header <tt>bar</tt> is accessible as <tt>request.headers.bar</tt>. Assume that the action is defined for the url <tt>/foo/bar</tt> and the request url is <tt>/foo/bar/hugo/egon</tt>. Then the suffix parts <tt>[ "hugon", "egon" ]</tt> are availible in <tt>request.suffix</tt>.

The callback must define fill the <em>response</em>.

<ul><li><tt><em>response</em>.responseCode</tt>: the response code</li><li><tt><em>response</em>.contentType</tt>: the content type of the response</li><li><tt><em>response</em>.body</tt>: the body of the response</li></ul>


You can use the functions <tt>ResultOk</tt> and <tt>ResultError</tt> to easily generate a response.

<em>options.parameters</em>

Normally the paramaters are passed to the callback as strings. You can use the <em>options</em>, to force a converstion of the parameter to

<ul><li><tt>"collection"</tt> </li><li><tt>"collection-identifier"</tt> </li><li><tt>"collection-name"</tt> </li><li><tt>"number"</tt> </li><li><tt>"string"</tt> </li></ul>



 <hr>



<a name="1JSModuleActionsResultError"></a>
<b>actions.resultError(<em>req</em>, <em>res</em>, <em>code</em>, <em>errorNum</em>, <em>errorMessage</em>, <em>headers</em>, <em>keyvals</em>)</b>

The functions generates an error response. The response body is an array with an attribute <tt>errorMessage</tt> containing the error message <em>errorMessage</em>, <tt>error</tt> containing <tt>true</tt>, <tt>code</tt> containing <em>code</em>, <tt>errorNum</tt> containing <em>errorNum</em>, and <tt>errorMessage</tt> containing the error message <em>errorMessage</em>. <em>keyvals</em> are mixed into the result. 


 <hr>



<a name="1JSModuleActionsGetErrorMessage"></a>
<b>actions.getErrorMessage(<em>code</em>)</b>

Returns the error message for an error code. 


 <hr>



<a name="1JSModuleActionsHTTP"></a>

## Standard HTTP Result Generators

<a name="1JSModuleActionsResultOk"></a>
 <tt><b>actions.resultOk(<em>req</em>, <em>res</em>, <em>code</em>, <em>result</em>, <em>headers</em></b></tt>)}

The functions defines a response. <em>code</em> is the status code to return. <em>result</em> is the result object, which will be returned as JSON object in the body. <tt>headers</tt> is an array of headers to returned. The function adds the attribute <tt>error</tt> with value <tt>false</tt> and <tt>code</tt> with value <em>code</em> to the <em>result</em>. 


 <hr>



<a name="1JSModuleActionsResultBad"></a>
<b>actions.resultBad(<em>req</em>, <em>res</em>, <em>error-code</em>, <em>msg</em>, <em>headers</em>)</b>

The functions generates an error response. 


 <hr>



<a name="1JSModuleActionsResultNotFound"></a>
<b>actions.resultNotFound(<em>req</em>, <em>res</em>, <em>msg</em>, <em>headers</em>)</b>

The functions generates an error response. 


 <hr>



<a name="1JSModuleActionsResultUnsupported"></a>
<b>actions.resultUnsupported(<em>req</em>, <em>res</em>, <em>headers</em>)</b>

The functions generates an error response. 


 <hr>



<a name="1JSModuleActionsAvocadoDB"></a>

## AvocadoDB Result Generators

<a name="1JSModuleActionsCollectionNotFound"></a>
<b>actions.collectionNotFound(<em>req</em>, <em>res</em>, <em>collection</em>, <em>headers</em>)</b>

The functions generates an error response. 


 <hr>



<a name="1JSModuleActionsIndexNotFound"></a>
<b>actions.collectionNotFound(<em>req</em>, <em>res</em>, <em>collection</em>, <em>index</em>, <em>headers</em>)</b>

The functions generates an error response. 


 <hr>



<a name="1JSModuleActionsResultException"></a>
<b>actions.resultException(<em>req</em>, <em>res</em>, <em>err</em>, <em>headers</em>)</b>

The functions generates an error response. 


 


