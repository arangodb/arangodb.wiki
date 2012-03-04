# Module "actions"

The action module provides the infrastructure for defining HTTP actions.

<hr>

<ol><li>
<a href="JSModuleActions#wiki-1JSModuleActionsDefineHttp">defineHttp</a>
</li></ol>



<hr>



<a name="1JSModuleActionsDefineHttp"></a>
<b>defineHttp(<em>options</em>)</b>

Defines a new action. The <em>options</em> are as follows:

<em>options.url</em>

The URL, which can be used to access the action. This path might contain
slashes. Note that this action will also be call, if a url is given such
that <em>options.url</em> is a prefix of the given url and no longer
definition matches.

<em>options.context</em>

The context to which this actions belongs. Possible values are "admin",
"monitoring", "api", and "user". All contexts apart from "user" are
reserved for system actions and are database independent. All actions
except "user" and "api" are executed in a different worker queue than
the normal queue for clients. The "api" actions are used by the client
api to communicate with the AvocadoDB server. Both the "api" and "user"
actions are using the same worker queue.

Note that the url for "user" actions is automatically prefixed with
<tt>action</tt>.

It is possible to specify a list of contexts, in case an actions belongs
to more than one context.

<em>options.callback</em>(<em>request</em>, <em>response</em>)

The request argument contains a description of the request. A request
parameter <tt>foo</tt> is accessible as <tt>request.parametrs.foo</tt>.
A request header <tt>bar</tt> is accessible as
<tt>request.headers.bar</tt>. Assume that the action is defined for the
url "/foo/bar" and the request url is "/foo/bar/hugo/egon". Then the
suffix parts {[ "hugon", "egon" ]} are availible in
<tt>request.suffix</tt>.

The callback must define fill the <em>response</em>.

<ul><li>
<tt><em>response</em>.responseCode</tt>: the response code
</li><li>
<tt><em>response</em>.contentType</tt>: the content type of the response
</li><li>
<tt><em>response</em>.body</tt>: the body of the response
</li></ul>


You can use the functions <tt>actionResult</tt> and <tt>actionError</tt>
to easily generate a response.

<em>options.parameters</em>

Normally the paramaters are passed to the callback as strings. You can
use the <em>options</em>, to force a converstion of the parameter to

<ul><li>
<tt>"collection"</tt>
</li><li>
<tt>"collection-identifier"</tt>
</li><li>
<tt>"number"</tt>
</li><li>
<tt>"string"</tt>
</li></ul>









