# Index usage

When executing a query, the database will automatically check if it can
use an index to speed up the query. It will check all available indexes
for the collections used in the query and will picks the ones that are
(most) appropriate. This process is called index selection.

The index selection is done for each collection used in a query. If a
collection is used multiple times in a query (e.g. <tt>users u1 INNER
JOIN users u2 ON (u1.id == u2.id)</tt>, then there will be a separate
index selection per collection instance.

<a name="1IndexRequirement"></a>
## Requirements

Which index is used depends on which indexes are available for the
collections used and what is contained in the query's WHERE and JOIN
conditions.

An index can only be used if the WHERE/JOIN conditions refer to indexed
attributes. It depends on the index type what kinds of comparisons are
allowed in order to use the index. For example, the primary index and
hash indexes only support equality comparisons whereas other index types
might allow range queries as well. It also depends on the index type
whether just a subset of the indexed attributes is sufficient in order
to use an index.

The query optimizer needs to detect that an index can actually be used,
and it will only allow using indexes if the indexed attributes are not
used in combination with logical <tt>||</tt> or logical <tt>!</tt>.
Furthermore, the optimizer currently cannot make use of indexes if the
same attribute is compared to multiple values at the same time (i.e. a
so-called in-list comparison). For example, the following condition
would not allow to use an index: <tt>WHERE users.id == 3 || users.id ==
4 || users.id == 9</tt>

There is no way to explicitly specify which index to use/prefer/reject
in a query as there sometimes is in other database products.

<a name="1IndexTypes"></a>
## Index types

There are the following index types:
<ul><li>
primary index (automatically created for the "\_id" attribute of a
collection)
</li><li>
hash index (used-defined index on one or many attributes of a
collection)
</li><li>
geo index (user-defined index on two attributes of a collection)
</li></ul>


<a name="1PrimaryIndex"></a>
### Primary index

The collection's primary index will only be used to access the documents
of a collection if the WHERE/JOIN condition for the collection contains
an equality predicate for the <tt>_id</tt> attribute. The compare value
must either be a string constant (e.g. <tt>u.*id ==
"345055525:346693925"</tt> or a reference to another attribute (e.g.
<tt>u.\_id == x.value</tt>.

A collection's primary index will not be used for any comparison other
than equality comparisons or for multi-attribute predicates.

<a name="1HashIndex"></a>
### Hash index

Hash indexes for collections can be used if all of the indexed
attributes are specified in the WHERE/JOIN condition. It is not
sufficient to use just a subset of the indexed attributes in a query.
The condition for each attribute must also be an equality predicate. The
compare value must be a string or numeric constant or a reference to
another attribute.

Provided there is an index on <tt>u.first</tt> and <tt>u.last</tt>, the
index could be used for the following predicates:
<ul><li>
<tt>u.first == 'Jack' && u.last == 'Sparrow'</tt>
</li><li>
<tt>u.last == 'Sparrow' && u.first == 'Jack'</tt>
</li></ul>


A hash index will not be used for any comparison other than equality
comparsions or for conditions that do not contain all indexed
attributes.

<a name="1GeoIndex"></a>
### Geo index

Geo indexes are automatically used when a geo restriction is specified
for a collection in the FROM clause of a query. Geo indexes are ignored
for all other conditions specified in the ON or WHERE clauses of a
query.

<a name="1IndexPreference"></a>
## Index preference

As mentioned before, The index selection process will pick the most
appropriate index for each collection. The definition of "appropriate"
in this context is:

<ul><li>
If a geo restriction is specified for a collection, the most appropriate
geo index for the collection will be used. If there is no geo index
defined for the collection, the query will fail.
</li><li>
If no geo restriction is specified and the primary index can be used,
the primary index will be used. The reason for this is that the primary
index is unique and guaranteed to return at most one document.
Furthermore, the primary index is present in memory anyway and access to
it is fast.
</li><li>
If the primary index cannot be used, all candidate hash indexes will be
checked. If there are multiple candidate, the hash index with the most
attributes indexes is picked. The assumption behind this is that the
more attributes are indexed, the less selective the index is expected to
be and the less documents it is supposed to return for each compare
value. If there is only one candidate hash index, it will be used.
</li><li>
If no index can be used to access the documents in a collection, a full
collection scan will be done.
</li></ul>






