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



<a name="1DefineActionDefineAction"></a> <b>defineAction(<em>name</em>,
<em>callback</em>)</b>

Defines an action named <em>name</em>, which might contain slashes. The
action can be accessed using the path <tt>/\_action/<em>name</em></tt>.
The callback function is executed as soon as a request is received.

<em>callback</em>(<em>request</em>, <em>response</em>)

The request arguments contains a description of the request. A request
parameter <tt>foo</tt> is accessible as <tt>request.foo</tt>.

The callback must define the <em>response</em>.

<ul><li>
<tt><em>response</em>.responseCode</tt>: the response code
</li><li>
<tt><em>response</em>.contentType</tt>: the content type of the response
</li><li>
<tt><em>response</em>.body</tt>: the body of the response
</li></ul>


<b>defineAction(<em>request</em>, <em>response</em>,
<em>options</em>)</b>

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


    defineAction("pagination",
      function (req, res) {
        var result = req.collection.all();

        queryResult(req, res, result);
       },
       {
         parameters : {
           collection : "collection",
           blocksize : "number",
           page : "number"
         }
       }
    );

<a name="1DefineActionDefineSystemAction"></a>
<b>defineSystemAction(<em>name</em>, <em>callback</em>)</b>

This function works like <tt>defineAction</tt> but defines a system
action instead of a user action. A system action is only available in
the administration interface and the access path is
<tt>/\_system/<em>name</em></tt>.

<b>defineSystemAction(<em>request</em>, <em>response</em>,
<em>options</em>)</b>

This function works like <tt>defineAction</tt> but defines a system
action instead of a user action. A system action is only available in
the administration interface and the access path is
<tt>/\_action/<em>name</em></tt>.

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
