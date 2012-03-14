# Simple Queries

Simple queries can be used if the query condition is straight forward
simple, i. e., a document reference, all documents, a query-by-example,
or a simple geo query. In a simple query you can specify exactly one
collection and one condition. The result can then be sorted and result
can be split into pages.

<hr>

<ol><li>
<a href="SimpleQueries#wiki-1SimpleQueriesQueries">Queries</a>
<ol><li>
<a href="SimpleQueries#wiki-1SimpleQueryDocument">db.<var>collection</var>.document(<var>document-reference</var>)</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueryAll">db.<var>collection</var>.all()</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQuerySelect">db.<var>collection</var>.select()</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueryCount"><var>query</var>.count()</a>
</li></ol>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueriesGeoQueries">Geo Queries</a>
<ol><li>
<a href="SimpleQueries#wiki-1SimpleQueryNear">db.<var>collection</var>.near()</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueryWithin">db.<var>collection</var>.within()</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueryGeo">db.<var>collection</var>.geo()</a>
</li></ol>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueriesEdgesQueries">Edges
Queries</a>
<ol><li>
<a href="SimpleQueries#wiki-1SimpleQueryEdges">edges.<var>collection</var>.edges()</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueryInEdges">edges.<var>collection</var>.inEdges()</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueryOutEdges">edges.<var>collection</var>.outEdges()</a>
</li></ol>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueriesPagination">Pagination</a>
<ol><li>
<a href="SimpleQueries#wiki-1SimpleQueryLimit"><var>query</var>.limit(<var>limit</var>)</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQuerySkip"><var>query</var>.skip(<var>skip</var>)</a>
</li></ol>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueriesSequentialAccess">Sequential
Access</a>
<ol><li>
<a href="SimpleQueries#wiki-1SimpleQueryHasNext"><var>query</var>.hasNext()</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueryNext"><var>query</var>.next()</a>
</li><li>
<a href="SimpleQueries#wiki-1SimpleQueryNextRef"><var>query</var>.nextRef()</a>
</li></ol>
</li></ol>



<hr>



<a name="1SimpleQueriesQueries"></a>
## Queries

<a name="1SimpleQueryDocument"></a>
<b>document(<em>document-identifier</em>)</b>

The <tt>document</tt> operator finds a document given it's identifier.
It returns the document. Undefined is returned if the document
identifier is not valid.

Note that the returned docuement contains two pseudo-attributes, namely
<tt>_id</tt> and <tt>_rev</tt>. The attribute <tt>_id</tt> contains the
document reference and <tt>_rev</tt> contains the document revision.

<b>Examples</b>

    avocado> id = db.examples.save({ Hallo : "World" });
    "148759:5437094"

    avocado> doc = db.examples.document(id);
    { "Hallo" : "World", "_id" : "148759:5437094", "_rev" : 5437095 }

<hr>



<a name="1SimpleQueryAll"></a>
<hr>



<a name="1SimpleQuerySelect"></a>
<hr>



<a name="1SimpleQueryCount"></a>
<a name="1SimpleQueriesGeoQueries"></a>
## Geo Queries

The AvocadoDB allows to selects documents based on geographic
coordinates. In order for this to work, a geo-spatial index must be
defined. This index will use a very elaborate algorithm to lookup
neighbours that is a magnitude faster than a simple R\* index.

In general a geo coordinate is a pair of latitude and longitude. This
can either be an list with two elements like <tt>[ -10, +30 ]</tt>
(latitude first, followed by longitude) or an object like <tt>{ lon:
-10, lat: +30 }</tt>. In order to find all documents within a given
radius around a coordinate use the <tt>within</tt> operator. In order to
find all documents near a given document use the <tt>near</tt> operator.

It is possible to define more than one geo-spatial index per collection.
In this case you must give a hint using the <tt>geo</tt> operator which
of indexes should be used in a query.

<hr>



<a name="1SimpleQueryNear"></a>
<hr>



<a name="1SimpleQueryWithin"></a>
<hr>



<a name="1SimpleQueryGeo"></a>
<a name="1SimpleQueriesEdgesQueries"></a>
## Edges Queries

<a name="1SimpleQueryEdges"></a> <b>edges(<em>vertices</em>)</b>

The <tt>edges</tt> operator finds all edges starting from (outbound) or
ending in (inbound) a document from <em>vertices</em>.

<b>Examples</b>

    avocado> edges.edges-collection.edges("195189:1702517");
    [ { _id : 2030197:3537525, _rev : 3537525, _from : 195189:1702517, _to : 195189:1833589, label : knows } ]

<hr>



<a name="1SimpleQueryInEdges"></a> <b>inEdges(<em>vertices</em>)</b>

The <tt>edges</tt> operator finds all edges ending in (inbound) a
document from <em>vertices</em>.

<b>Examples</b>

    avocado> edges.edges-collection.edges("195189:1702517");
    [ { _id : 2030197:3537525, _rev : 3537525, _from : 195189:1702517, _to : 195189:1833589, label : knows } ]

<hr>



<a name="1SimpleQueryOutEdges"></a> <b>outEdges(<em>vertices</em>)</b>

The <tt>edges</tt> operator finds all edges starting from (outbound) a
document from <em>vertices</em>.

<b>Examples</b>

    avocado> edges.edges-collection.inEdges("195189:1702517");
    [ { _id : 2030197:3537525, _rev : 3537525, _from : 195189:1702517, _to : 195189:1833589, label : knows } ]

<a name="1SimpleQueriesPagination"></a>
## Pagination

If, for example, you display the result of a user search, then you are
in general not interested in the completed result set, but only the
first 10 or so documents. Or maybe the next 10 documents for the second
page. In this case, you can the <tt>skip</tt> and <tt>limit</tt>
operators. These operators works like LIMIT in MySQL.

<tt>skip</tt> used together with <tt>limit</tt> can be used to implement
pagination. The <tt>skip</tt> operator skips over the first n documents.
So, in order to create result pages with 10 result documents per page,
you can use <tt>skip(n \* 10).limit(10)</tt> to access the 10 documents
on the n.th page. This result should be sorted, so that the pagination
works in a predicable way.

<a name="1SimpleQueryLimit"></a>
<hr>



<a name="1SimpleQuerySkip"></a>
<a name="1SimpleQueriesSequentialAccess"></a>
## Sequential Access

<a name="1SimpleQueryHasNext"></a>
<hr>



<a name="1SimpleQueryNext"></a>
<hr>



<a name="1SimpleQueryNextRef"></a>
