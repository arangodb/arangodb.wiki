# Avocado Script

All the actions and transactions are programmed in JavaScript. The
AvocadoDB provides a fluent interface in JavaScript to access the
database directly together with a set of support function. A fluent
interface is implemented by using method chaining to relay the
instruction context of a subsequent call. The AvocadoDB defines the
following methods:

<ul><li>
selection by example
</li><li>
field selection (aka projection)
</li><li>
sorting
</li><li>
pagination of the result-set
</li></ul>


Advanced topics are

<ul><li>
geo coordinates
</li></ul>


A complete list of the available JavaScript functions can be found
<a href="JavaScriptFunc">here</a>.

<a name="1FirstStepsFI"></a>
## First Steps

All documents are stored in collections. All collections are stored in a
database.

    avocado> db;
    [vocbase at "/var/lib/avocado"]

Printing the <tt>db</tt> variable will show you the location, where the
datafiles of the collections are stored by default.

Creating a collection is simple. It will automatically be created when
accessing the members of the <tt>db</tt>.

    avocado> db.names;
    [new born collection "names"]

If the collections does not exists, it is called a new-born. No file has
been created so far. If you access the collection, then the directory
and corresponding files will be created.

    avocado> db.names.count();
    0

    avocado> db.names;
    [collection "names"]

If you restart the server and access the collection again, it will now
show as "unloaded".

    avocado> db.names;
    [unloaded collection "names"]

    avocado> db.names.count();
    0

    avocado> db.names;
    [collection "names"]

In order to create new documents in a collection, use the <tt>save</tt>
operator.

    avocado> db.names.save( { name : "Meier", first_name : "Hugo", age : 30 } );
    "144723:1935857"

    avocado> db.names.save( { name : "Meier", first_name : "Egon", age : 29 } );
    "144723:2001393"

    avocado> db.names.save( { name : "Meier", first_name : "Meier", age : 51 } );
    "144723:2066929"

In order to select all elements of a collection, one can use the
<tt>all</tt> operator.

    avocado> db.names.all();
    { "age" : 29, "name" : "Meier", "first_name" : "Egon", "_id" : "144723:2001393" }
    { "age" : 51, "name" : "Meier", "first_name" : "Meier", "_id" : "144723:2066929" }
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "144723:1935857" }

This will select all documents and prints the first 20 documents. If
there are more than 20 documents, then <tt>...more results...</tt> is
printed and you can use the variable <tt>it</tt> to access the next 20
document.

    avocado> for (i = 0;  i < 30;  ++i) { db.examples.save({ name : "Name" + i, first_name : "Yes", age : i }) }

    avocado> db.examples.all();
    { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    .
    .
    { "age" : 1, "name" : "Name1", "first_name" : "Yes", "_id" : "9496015:11061109" }
    { "age" : 7, "name" : "Name7", "first_name" : "Yes", "_id" : "9496015:11454325" }
    ...more results...

    avocado> it;
    { "age" : 5, "name" : "Name5", "first_name" : "Yes", "_id" : "9496015:11323253" }
    { "age" : 26, "name" : "Name26", "first_name" : "Yes", "_id" : "9496015:12699509" }
    .
    .
    { "age" : 13, "name" : "Name13", "first_name" : "Yes", "_id" : "9496015:11847541" }
    { "age" : 4, "name" : "Name4", "first_name" : "Yes", "_id" : "9496015:11257717" }

In the above examples <tt>db.examples.all()</tt> defines a query.
Printing that query, executes the query and returns a cursor to the
result set. The first 20 documents are printed and the query (resp.
cursor) is assigned to the variable <tt>it</tt>.

A query can also be executed using <tt>hasNext</tt> and <tt>next</tt>.

    avoado> var cursor = db.examples.limit(3);

    avoado> for (var i = 0;  cursor.hasNext();  ++i) { print(i + ": " + toJson(cursor.next())); }
    0: { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    1: { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    2: { "age" : 6, "name" : "Name6", "first_name" : "Yes", "_id" : "9496015:11388789" }

Next steps:

<ul><li>
learn about SelectionByExample
</li><li>
learn about FieldSelection
</li><li>
learn about Sorting
</li><li>
learn about <a href="SimpleQueries#wiki-1Pagination">Pagination</a>
</li><li>
learn about <a href="GeoCoordinates">Geo Coordinates</a>
</li><li>
look at all the <a href="JavaScriptFunc">JavaScript Functions</a>
</li></ul>






