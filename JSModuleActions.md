# Module "actions"

The action module provides the infrastructure for defining HTTP actions.

<hr>

 <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsBasics">Basics</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsDefineHttp">actions.defineHttp</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultError">actions.resultError</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsGetErrorMessage">actions.getErrorMessage</a> </li></ol>
</li><li><a href="JSModuleActions#wiki-1JSModuleActionsHTTP">Standard HTTP Result Generators</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsResultOk">actions.resultOK</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultBad">actions.resultBad</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultNotFound">actions.resultNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultUnsupported">actions.resultUnsupported</a> </li></ol>
</li><li><a href="JSModuleActions#wiki-1JSModuleActionsArangoDB">ArangoDB Result Generators</a> <ol><li><a href="JSModuleActions#wiki-1JSModuleActionsCollectionNotFound">actions.collectionNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsIndexNotFound">actions.indexNotFound</a> </li><li><a href="JSModuleActions#wiki-1JSModuleActionsResultException">actions.resultException</a> </li></ol>
</li></ol>


 <hr>



<a name="1JSModuleActionsBasics"></a>

## Basics

<a name="1JSModuleActionsDefineHttp"></a>
 XMLMISSING actions.defineHttp( XMLMISSING options XMLMISSING ) XMLMISSING 

Defines a new action. The  XMLMISSING options XMLMISSING  are as follows:

 XMLMISSING options.url XMLMISSING 

The URL, which can be used to access the action. This path might contain slashes. Note that this action will also be called, if a url is given such that  XMLMISSING options.url XMLMISSING  is a prefix of the given url and no longer definition matches.

 XMLMISSING options.prefix XMLMISSING 

If <tt>false</tt>, then only use the action for exact matches. The default is <tt>true</tt>.

 XMLMISSING options.context XMLMISSING 

The context to which this actions belongs. Possible values are "admin", "monitoring", "api", and "user". All contexts apart from "user" are reserved for system actions and are database independent. All actions except "user" and "api" are executed in a different worker queue than the normal queue for clients. The "api" actions are used by the client api to communicate with the ArangoDB server. Both the "api" and "user" actions are using the same worker queue.

It is possible to specify a list of contexts, in case an actions belongs to more than one context.

Note that the url for "user" actions is automatically prefixed with <tt>_action</tt>. This applies to all specified contexts. For example, if the context contains "admin" and "user" and the url is <tt>hallo</tt>, then the action is accessible under <tt>/_action/hallo</tt> - even for the admin context.

 XMLMISSING options.callback XMLMISSING ( XMLMISSING request XMLMISSING ,  XMLMISSING response XMLMISSING )

The request argument contains a description of the request. A request parameter <tt>foo</tt> is accessible as <tt>request.parametrs.foo</tt>. A request header <tt>bar</tt> is accessible as <tt>request.headers.bar</tt>. Assume that the action is defined for the url <tt>/foo/bar</tt> and the request url is <tt>/foo/bar/hugo/egon</tt>. Then the suffix parts <tt>[ "hugon", "egon" ]</tt> are availible in <tt>request.suffix</tt>.

The callback must define fill the  XMLMISSING response XMLMISSING .

<ul><li><tt> XMLMISSING response XMLMISSING .responseCode</tt>: the response code</li><li><tt> XMLMISSING response XMLMISSING .contentType</tt>: the content type of the response</li><li><tt> XMLMISSING response XMLMISSING .body</tt>: the body of the response</li></ul>


You can use the functions  XMLMISSING ResultOk XMLMISSING  and  XMLMISSING ResultError XMLMISSING  to easily generate a response.

 XMLMISSING options.parameters XMLMISSING 

Normally the parameters are passed to the callback as strings. You can use the  XMLMISSING options XMLMISSING , to force a converstion of the parameter to

<ul><li><tt>"collection"</tt> </li><li><tt>"collection-identifier"</tt> </li><li><tt>"collection-name"</tt> </li><li><tt>"number"</tt> </li><li><tt>"string"</tt> </li></ul>


 <hr>



<a name="1JSModuleActionsResultError"></a>
 XMLMISSING actions.resultError( XMLMISSING req XMLMISSING ,  XMLMISSING res XMLMISSING ,  XMLMISSING code XMLMISSING ,  XMLMISSING errorNum XMLMISSING ,  XMLMISSING errorMessage XMLMISSING ,  XMLMISSING headers XMLMISSING ,  XMLMISSING keyvals XMLMISSING ) XMLMISSING 

The function generates an error response. The response body is an array with an attribute <tt>errorMessage</tt> containing the error message  XMLMISSING errorMessage XMLMISSING , <tt>error</tt> containing <tt>true</tt>, <tt>code</tt> containing  XMLMISSING code XMLMISSING , <tt>errorNum</tt> containing  XMLMISSING errorNum XMLMISSING , and <tt>errorMessage</tt> containing the error message  XMLMISSING errorMessage XMLMISSING .  XMLMISSING keyvals XMLMISSING  are mixed into the result. 

 <hr>



<a name="1JSModuleActionsGetErrorMessage"></a>
 XMLMISSING actions.getErrorMessage( XMLMISSING code XMLMISSING ) XMLMISSING 

Returns the error message for an error code. 

 <hr>



<a name="1JSModuleActionsHTTP"></a>

## Standard HTTP Result Generators

<a name="1JSModuleActionsResultOk"></a>
 XMLMISSING actions.resultOk( XMLMISSING req XMLMISSING ,  XMLMISSING res XMLMISSING ,  XMLMISSING code XMLMISSING ,  XMLMISSING result XMLMISSING ,  XMLMISSING headers XMLMISSING  XMLMISSING )}

The function defines a response.  XMLMISSING code XMLMISSING  is the status code to return.  XMLMISSING result XMLMISSING  is the result object, which will be returned as JSON object in the body. <tt>headers</tt> is an array of headers to returned. The function adds the attribute <tt>error</tt> with value <tt>false</tt> and <tt>code</tt> with value  XMLMISSING code XMLMISSING  to the  XMLMISSING result XMLMISSING . 

 <hr>



<a name="1JSModuleActionsResultBad"></a>
 XMLMISSING actions.resultBad( XMLMISSING req XMLMISSING ,  XMLMISSING res XMLMISSING ,  XMLMISSING error-code XMLMISSING ,  XMLMISSING msg XMLMISSING ,  XMLMISSING headers XMLMISSING ) XMLMISSING 

The function generates an error response. 

 <hr>



<a name="1JSModuleActionsResultNotFound"></a>
 XMLMISSING actions.resultNotFound( XMLMISSING req XMLMISSING ,  XMLMISSING res XMLMISSING ,  XMLMISSING code XMLMISSING ,  XMLMISSING msg XMLMISSING ,  XMLMISSING headers XMLMISSING ) XMLMISSING 

The function generates an error response. 

 <hr>



<a name="1JSModuleActionsResultUnsupported"></a>
 XMLMISSING actions.resultUnsupported( XMLMISSING req XMLMISSING ,  XMLMISSING res XMLMISSING ,  XMLMISSING headers XMLMISSING ) XMLMISSING 

The function generates an error response. 

 <hr>



<a name="1JSModuleActionsArangoDB"></a>

## ArangoDB Result Generators

<a name="1JSModuleActionsCollectionNotFound"></a>
 XMLMISSING actions.collectionNotFound( XMLMISSING req XMLMISSING ,  XMLMISSING res XMLMISSING ,  XMLMISSING collection XMLMISSING ,  XMLMISSING headers XMLMISSING ) XMLMISSING 

The function generates an error response. 

 <hr>



<a name="1JSModuleActionsIndexNotFound"></a>
 XMLMISSING actions.collectionNotFound( XMLMISSING req XMLMISSING ,  XMLMISSING res XMLMISSING ,  XMLMISSING collection XMLMISSING ,  XMLMISSING index XMLMISSING ,  XMLMISSING headers XMLMISSING ) XMLMISSING 

The function generates an error response. 

 <hr>



<a name="1JSModuleActionsResultException"></a>
 XMLMISSING actions.resultException( XMLMISSING req XMLMISSING ,  XMLMISSING res XMLMISSING ,  XMLMISSING err XMLMISSING ,  XMLMISSING headers XMLMISSING ) XMLMISSING 

The function generates an error response. 

 


