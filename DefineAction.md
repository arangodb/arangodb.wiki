# Defining an Action

Actions are user defined functions and are stored in JavaScript files in
a directory called <tt>\_ACTIONS</tt> under the database directory.
System action are predefined actions used by the server. They are stored
in system wide directory.

<hr>

<ol><li>
<a href="DefineAction#wiki-1DefineActionDefineAction">defineAction</a>
</li><li>
<a href="DefineAction#wiki-1DefineActionDefineSystemAction">defineSystemAction</a>
</li><li>
<a href="DefineAction#wiki-1DefineActionActionResult">actionResult</a>
</li><li>
<a href="DefineAction#wiki-1DefineActionActionError">actionError</a>
</li><li>
<a href="DefineAction#wiki-1DefineActionQueryResult">queryResult</a>
</li><li>
<a href="DefineAction#wiki-1DefineActionQueryReferences">queryReferences</a>
</li></ol>



<hr>



<a name="1DefineActionDefineAction"></a>
<b>defineSystemAction(<em>name</em>, <em>queue</em>, <em>callback</em>,
<em>parameter</em>)</b>

Possible queues are:
<ul><li>
"CLIENT"
</li><li>
"SYSTEM"
</li><li>
"MONITORING"
</li></ul>





<a name="1DefineActionDefineSystemAction"></a>
<a name="1DefineActionActionResult"></a> <b>actionResult(<em>req</em>,
<em>res</em>, <em>code</em>, <em>result</em>)</b>

The functions returns a result object. <em>code</em> is the status code
to return.

<a name="1DefineActionActionError"></a> <b>actionError(<em>req</em>,
<em>res</em>, <em>errorMessage</em>)</b>

The functions returns an error message. The status code is 500 and the
returned object is an array with an attribute <tt>error</tt> containing
the error message <em>errorMessage</em>.

<a name="1DefineActionQueryResult"></a> <b>queryResult(<em>req</em>,
<em>res</em>, <em>query</em>)</b>

The functions returns the result of a query using pagination. It assumes
that the request has the numerical parameters <tt>blocksize</tt> and
<tt>page</tt> or <tt>offset</tt>. <tt>blocksize</tt> determines the
maximal number of result documents to return. You can either specify
<tt>page</tt> or <tt>offset</tt>. <tt>page</tt> is the number of pages
to skip, i. e. <tt>page</tt> \* <tt>blocksize</tt> documents.
<tt>offset</tt> is the number of documents to skip.

If you are using pagination, than the query must be a sorted query.

<a name="1DefineActionQueryReferences"></a>
<b>queryReferences(<em>req</em>, <em>res</em>, <em>query</em>)</b>

The methods works like <tt>queryResult</tt> but instead of the documents
only document identifiers are returned.
