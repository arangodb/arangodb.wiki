# Defining an Action

<b>defineAction(<em>name</em>, <em>callback</em>)</b>

Defines an action named <em>name</em>, which might contain slashes. The
action can be accessed using the path <tt>/_action/name</tt>. The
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

Actions are user defined functions and are stored in JavaScript files in
a directory called \_ACTIONS under the database directory. System action
are predefined actions used by the server. They are stored in system
wide directory.

<hr>

<ol><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingAll">all</a>
</li><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingDistance">distance</a>
</li><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingDocument">document</a>
</li><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingGeo">geo</a>
</li><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingLimit">limit</a>
</li><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingNear">near</a>
</li><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingSelect">select</a>
</li><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingSkip">skip</a>
</li><li>
<a href="ActionsQueryBuilding#wiki-1ActionsQueryBuildingWithin">within</a>
</li></ol>



<hr>



<b>defineAction(<em>name</em>, <em>callback</em>)</b>

Defines an action named <em>name</em>, which might contain slashes. The
action can be accessed using the path <tt>/_action/name</tt>. The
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

<b>defineSystemAction(<em>name</em>, <em>callback</em>)</b>

<b>defineSystemAction(<em>request</em>, <em>response</em>,
<em>options</em>)</b>

This functions works like <tt>defineAction</tt> but defines a system
action instead of a user action. A system action is only available in
the administration interface and the access path is
<tt>/_action/name</tt>.
