# Defining an Action

<b>defineAction(<em>name</em>, <em>callback</em>)</b>

Defines an action named <em>name</em>, which might contain slashes. The
action can be accessed using the path <tt>/\_action/name</tt>. The
callback function is executed as soon as a request is received.

<em>callback</em>(<em>request</em>, <em>response</em>)

The request arguments contains a description of the request. A request
parameter <tt>foo</tt> is accessible as <tt>request.foo</tt>.

The callback must define the <em>response</em>.

<ul><li>
<em>response</em>.responseCode: the response code
</li><li>
<em>response</em>.contentType: the content type of the response
</li><li>
<em>response</em>.body: the body of the response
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
