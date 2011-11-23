# JavaScript Functions

## Database Selection

[db](group__VocBase_1ga60b56e15398204693dc5ac3f674ac13d).<em>database</em>

## Database Functions

<b>parameter()</b>

Returns the collection parameter.

    avocado> db.examples.parameter();\n{\n "syncAfterObjects" : 0,\n "syncAfterBytes" : 0,\n "syncAfterTime" : 0,\n "journalSize" : 134217728 \n}\n__#3__

<b>parameter(<em>parameter-array</em>)</b>

Changes the collection parameter.

    avocado> db.examples.parameter({ syncAfterTime : 1 });\n{\n "syncAfterObjects" : 0,\n "syncAfterBytes" : 0,\n "syncAfterTime" : 1,\n "journalSize" : 134217728\n}\n__#3__ 




### Database Document Functions

<b>delete(<em>document-identifier</em>)</b>

Deletes a document with a given document identifier. If the document does not exists, then `false` is returned. If the document existed and was deleted, then `true` is returned. An exception is thrown in case of an error.

    eavocado> id = db.examples.save({ hallo : "world" });\n"148759:4083274"\n\navocado> db.examples.document(id);\n{ "hallo" : "world", "_id" : "148759:4083274" }\n\navocado> db.examples.delete(id);\ntrue\n\navocado> db.examples.document(id);\n\navocado> db.examples.delete(id);\nfalse\n\navocado> db.examples.delete("emil");\n(shell):1: expecting a document identifier\ndb.examples.delete("emil");\n            ^\n__#3__ 




<b>replace(<em>document-identifier</em>, <em>document</em>)</b>

Replaces an existing document. The <em>document-identifier</em> must point to a document in the current collection. This document is than replaced with the value given as second argument and the <em>document-identifier</em> is returned.

    avocado> id = db.examples.save({ Hallo : "World" });\n"148759:5437094"\n\navocado> db.examples.document(id);\n{ "Hallo" : "World", "_id" : "148759:5437094" }\n\navocado> db.examples.replace(id, { Hallo : "You" });\n5437094\n\navocado> db.examples.document(id);\n{ "Hallo" : "You", "_id" : "148759:5437094" }\n__#3__ 




<b>save(<em>document</em>)</b>

Saves a new document and returns the document-identifier.

    avocado> id = db.examples.save({ Hallo : "World" });\n"148759:5437094"\n\navocado> db.examples.document(id);\n{ "Hallo" : "World", "_id" : "148759:5437094" }\n__#3__ 




### Database Index Functions

<b>dropIndex(<em>index-identifier</em>)</b>

Drops the index. If the index does not exists, then `false` is returned. If the index existed and was dropped, then `true` is returned.

    avocado> db.examples.ensureGeoIndex("location");\n4545321\n\navocado> db.examples.getIndexes();\n[ { "iid" : 4545321, "type" : "geo", "location" : "location" } ]\n\navocado> db.examples.dropIndex(4545321);\ntrue\n\navocado> db.examples.getIndexes();\n[]\n\navocado> db.examples.dropIndex(4545321);\nfalse\n__#3__ 




<b>ensureGeoIndex(<em>location</em>)</b>

Creates a geo-spatial index on all documents using <em>location</em> as path to the coordinates. The value of the attribute must be a list with at least two double values. The list must contain the latitiude (first value) and the longitude (second value). All documents, which do not have the attribute path or with value that are not suitable, are ignored.

In case that the index was successfully created, the index indetifier is returned.

    avocado> db.geo.drop();\ntrue\n\navocado> db.geo.ensureGeoIndex("loc");\n162534834\n\navocado> for (i = -90;  i <= 90;  i += 10) \n.......>   for (j = -180; j <= 180; j += 10)\n.......>     db.geo.save({ name : "Name" + i + "-" + j,\n.......>                   loc: [ i, j ] });\n\navocado> db.geo.count();\n357\n\navocado> db.geo.near(0,0);\n{ "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900" }\n{ "name" : "Name0-10", "loc" : [ 0, 10 ], "_id" : "162972:24673436" }\n.\n.\n{ "name" : "Name-20--10", "loc" : [ -20, -10 ], "_id" : "162972:19692700" }\n{ "name" : "Name-10--20", "loc" : [ -10, -20 ], "_id" : "162972:22051996" }\n...more results...\n\navocado> db.geo.near(0,0).count();\n100\n__#3__

<b>ensureGeoIndex(<em>location</em>, `true`)</b>

As above which the exception, that the order within the list is longitude followed by latitiude. This corresponds to the format described in



<b>ensureGeoIndex(<em>latitiude</em>, <em>longitude</em>)</b>

Creates a geo-spatial index on all documents using <em>latitiude</em> and <em>longitude</em> as paths the latitiude and the longitude. The value of the attribute <em>latitiude</em> and of the attribute <em>longitude</em> must a double. All documents, which do not have the attribute paths or which values are not suitable, are ignored.

In case that the index was successfully created, the index indetifier is returned.

    avocado> db.geo2.drop();\ntrue\n\navocado> db.geo2.ensureGeoIndex("location.latitude", "location.longitude");\n23735273\n\navocado> for (i = -90;  i <= 90;  i += 10) \n.......>   for (j = -180; j <= 180; j += 10)\n.......>     db.geo2.save({ name : "Name" + i + "-" + j,\n.......>                    location: { latitude : i,\n.......>                                longitude : j } });\n\navocado> db.geo2.near(0,0);\n{ "location" : { "latitude" : 0, "longitude" : 0 },\n  "name" : "Name0-0", \n  "_id" : "48956356:73466820" }\n{ "location" : { "latitude" : 0, "longitude" : -10 },\n  "name" : "Name0--10",\n  "_id" : "48956356:73401284" }\n.\n.\n{ "location" : { "latitude" : 20, "longitude" : -10 },\n  "name" : "Name20--10",\n  "_id" : "48956356:75891652" }\n{ "location" : { "latitude" : 10, "longitude" : 20 },\n  "name" : "Name10-20",\n  "_id" : "48956356:74843076" }\n...more results...\n__#3__ 




<b>getIndexes()</b>

Returns a list of all indexes defined for the collection.

    avocado> db.examples.getIndexes();\n[\n { "iid" : 4701883, "type" : "geo", "location" : "work" },\n { "iid" : 4545321, "type" : "geo", "location" : "home" }\n]\n__#3__ 




## Query Functions

### Query Building Functions

<b>all()</b>

Selects all documents of a collection and returns a cursor.

    avocado> db.five.save({ doc : 1 })\n"5961858:7207042"\navocado> db.five.save({ doc : 2 });\n"5961858:7272578"\navocado> db.five.save({ doc : 3 });\n"5961858:7338114"\navocado> db.five.save({ doc : 4 });\n"5961858:7403650"\navocado> db.five.save({ doc : 5 });\n"5961858:7469186"\n\navocado> db.five.all();\n{ "doc" : 2, "_id" : "5961858:7272578" }\n{ "doc" : 4, "_id" : "5961858:7403650" }\n{ "doc" : 3, "_id" : "5961858:7338114" }\n{ "doc" : 1, "_id" : "5961858:7207042" }\n{ "doc" : 5, "_id" : "5961858:7469186" }\n__#3__ 




<b>distance()</b>

Aguments the result-set of a `near` or `within` query with the distance between the document and the given point. The distance is returned in an attribute `_distance`. This is the distance in meters.

    avocado> db.geo.ensureGeoIndex("loc");\n162534834\n\navocado> for (i = -90;  i <= 90;  i += 10) \n.......>   for (j = -180; j <= 180; j += 10)\n.......>     db.geo.save({ name : "Name" + i + "-" + j,\n.......>                   loc: [ i, j ] });\n\navocado> db.geo.near(0,0).distance();\n{ "name" : "0_0",\n  "loc" : [ 0, 0 ],\n  "_id" : "144958:24840824", "_distance" : 0 }\n{ "name" : "0_10",\n  "loc" : [ 0, 10 ],\n  "_id" : "144958:24906360",\n  "_distance" : 1111949.2664455874 }\n.\n.\n{ "name" : "-20_-10",\n  "loc" : [ -20, -10 ],\n  "_id" : "144958:19925624",\n  "_distance" : 2476171.4106209576 }\n{ "name" : "-10_-20",\n  "loc" : [ -10, -20 ], \n  "_id" : "144958:22284920",\n  "_distance" : 2476171.4106209576 }\n...more results...\n__#3__

<b>distance(<em>name</em>)</b>

Same as above, with the exception, that the distance is returned in an attribute called <em>name</em>.

    avocado> db.geo.near(0,0).distance("name");\n{ "name" : "0_0",\n  "loc" : [ 0, 0 ],\n  "_id" : "144958:24840824",\n  "name" : 0 }\n{ "name" : "0_10",\n  "loc" : [ 0, 10 ],\n  "_id" : "144958:24906360",\n  "name" : 1111949.2664455874 }\n.\n.\n{ "name" : "-20_-10",\n  "loc" : [ -20, -10 ],\n  "_id" : "144958:19925624",\n  "name" : 2476171.4106209576 }\n{ "name" : "-10_-20",\n  "loc" : [ -10, -20 ], \n  "_id" : "144958:22284920",\n  "name" : 2476171.4106209576 }\n...more results...\n__#3__ 




<b>document(<em>document-identifier</em>)</b>

The `document` operator finds a document given it's identifier. It returns the empty result set or a result set containing the document with document identifier <em>document-identifier</em>.

    avocado> var x = db.examples.all().next();\n\navocado> db.examples.document(x._id);\n{ "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }\n__#3__ 




<b>geo(<em>location</em>)</b>

The next `near` operator will use the specific geo-spatial index.

<b>geo(<em>location</em>, `true`)</b>

The next `near` or `within` operator will use the specific geo-spatial index.

<b>geo(<em>latitiude</em>, <em>longitude</em>)</b>

The next `near` or `within` operator will use the specific geo-spatial index.

Assume you have a location stored as list in the attribute `home` and a destination stored in the attribute `work`. Than you can use the `geo` operator to select, which coordinates to use in a near query.

    avocado> db.complex.drop()\ntrue\n\navocado> for (i = -90;  i <= 90;  i += 10)\n.......>   for (j = -180;  j <= 180;  j += 10) \n.......>     db.complex.save({ name : "Name_" + i + "_" + j, \n.......>                       home : [ i, j ], \n.......>                       work : [ -i, -j ] });\n\navocado> db.complex.near(0, 170).limit(5);\nencountered error while printing: cannot locate suitable geo index\n\navocado> db.complex.ensureGeoIndex("position");\navocado> db.complex.near(0, 170).limit(5);\n{ "name" : "Name_0_170", "home" : [ 0, 170 ], "work" : [ 0, -170 ], "_id" : "..." }\n{ "name" : "Name_0_180", "home" : [ 0, 180 ], "work" : [ 0, -180 ], "_id" : "..." }\n{ "name" : "Name_10_170", "home" : [ 10, 170 ], "work" : [ -10, -170 ], "_id" : "..." }\n{ "name" : "Name_-10_170", "home" : [ -10, 170 ], "work" : [ 10, -170 ], "_id" : "..." }\n{ "name" : "Name_0_-180", "home" : [ 0, -180 ], "work" : [ 0, 180 ], "_id" : "..." }\n\navocado> db.complex.geo("work").near(0, 170).limit(5);\nencountered error while printing: cannot locate suitable geo index\n\navocado> db.complex.ensureGeoIndex("work");\navocado> db.complex.geo("work").near(0, 170).limit(5);\n{ "name" : "Name_0_-170", "home" : [ 0, -170 ], "work" : [ 0, 170 ], "_id" : "..." }\n{ "name" : "Name_0_-180", "home" : [ 0, -180 ], "work" : [ 0, 180 ], "_id" : "..." }\n{ "name" : "Name_-10_-170", "home" : [ -10, -170 ], "work" : [ 10, 170 ], "_id" : "..." }\n{ "name" : "Name_10_-170", "home" : [ 10, -170 ], "work" : [ -10, 170 ], "_id" : "..." }\n{ "name" : "Name_0_180", "home" : [ 0, 180 ], "work" : [ 0, -180 ], "_id" : "..." }\n__#3__ 




<b>limit(<em>number</em>)</b>

Limits a result to the first <em>number</em> documents. Specifying a limit of `0` returns no documents at all. If you do not need a limit, just do not add the limit operator. If you specifiy a negtive limit of `-n`, this will return the last `n` documents instead.

    avocado> db.five.all();\n{ "doc" : 2, "_id" : "5961858:7272578" }\n{ "doc" : 4, "_id" : "5961858:7403650" }\n{ "doc" : 3, "_id" : "5961858:7338114" }\n{ "doc" : 1, "_id" : "5961858:7207042" }\n{ "doc" : 5, "_id" : "5961858:7469186" }\n\navocado> db.five.all().limit(2);\n{ "doc" : 2, "_id" : "5961858:7272578" }\n{ "doc" : 4, "_id" : "5961858:7403650" }\n\navocado> db.five.all().limit(-2);\n{ "doc" : 1, "_id" : "5961858:7207042" }\n{ "doc" : 5, "_id" : "5961858:7469186" }\n__#3__ 




<b>near(<em>latitiude</em>, <em>longitude</em>)</b>

This will find at most 100 documents near the coordinate (<em>latitiude</em>, <em>longitude</em>). The returned list is sorted according to the distance, with the nearest document coming first.

    avocado> db.geo.drop();\ntrue\n\navocado> db.geo.ensureGeoIndex("loc");\n162534834\n\navocado> for (i = -90;  i <= 90;  i += 10) \n.......>   for (j = -180; j <= 180; j += 10)\n.......>     db.geo.save({ name : "Name" + i + "-" + j,\n.......>                   loc: [ i, j ] });\n\navocado> db.geo.count();\n357\n\navocado> db.geo.near(0,0);\n{ "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900" }\n{ "name" : "Name0-10", "loc" : [ 0, 10 ], "_id" : "162972:24673436" }\n.\n.\n{ "name" : "Name-20--10", "loc" : [ -20, -10 ], "_id" : "162972:19692700" }\n{ "name" : "Name-10--20", "loc" : [ -10, -20 ], "_id" : "162972:22051996" }\n...more results...\n\navocado> db.geo.near(0,0).count();\n100\n__#3__

If you need the distance as well, then you can use

<b>near(<em>latitiude</em>, <em>longitude</em>).distance()</b>

This will add an attribute `_distance` to all documents returned, which contains the distance between the given point and the document in meter.

    avocado> db.geo.near(0,0).distance();\n{ "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "_distance" : 0 }\n{ "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "_distance" : 1111949.2664455874 }\n.\n.\n{ "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "_distance" : 2476171.4106209576 }\n{ "name" : "-10_-20", "loc" : [ -10, -20 ], "_id" : "144958:22284920", "_distance" : 2476171.4106209576 }\n...more results...\n__#3__

<b>near(<em>latitiude</em>, <em>longitude</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

    avocado> db.geo.near(0,0).distance("my_distance");\n{ "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "my_distance" : 0 }\n{ "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "my_distance" : 1111949.2664455874 }\n.\n.\n{ "name" : "20_10", "loc" : [ 20, 10 ], "_id" : "144958:29756024", "my_distance" : 2476171.4106209576 }\n{ "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "my_distance" : 2476171.4106209576 }\n...more results...\n__#3__

<b>near(<em>latitiude</em>, <em>longitude</em>).limit(<em>count</em>)</b>

Limits the result to <em>count</em> documents. Note that <em>count</em> can be more than 100. To get less or more than 100 documents with distances, use

<b>near(<em>latitiude</em>, <em>longitude</em>).distance().limit(<em>count</em>)</b>

This will return the first <em>count</em> documents together with their distances in meters.

    avocado> db.geo.near(0,0).limit(5);\n{ "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824" }\n{ "name" : "-10_0", "loc" : [ -10, 0 ], "_id" : "144958:22415992" }\n{ "name" : "0_-10", "loc" : [ 0, -10 ], "_id" : "144958:24775288" }\n{ "name" : "10_0", "loc" : [ 10, 0 ], "_id" : "144958:27265656" }\n{ "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360" }\navocado> db.geo.near(0,0).limit(5).distance();\n{ "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "_distance" : 0 }\n{ "name" : "-10_0", "loc" : [ -10, 0 ], "_id" : "144958:22415992", "_distance" : 1111949.2664455874 }\n{ "name" : "0_-10", "loc" : [ 0, -10 ], "_id" : "144958:24775288", "_distance" : 1111949.2664455874 }\n{ "name" : "10_0", "loc" : [ 10, 0 ], "_id" : "144958:27265656", "_distance" : 1111949.2664455874 }\n{ "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "_distance" : 1111949.2664455874 }\navocado> db.geo.near(0,0).distance("distance").limit(5)\n{ "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "distance" : 0 }\n{ "name" : "-10_0", "loc" : [ -10, 0 ], "_id" : "144958:22415992", "distance" : 1111949.2664455874 }\n{ "name" : "0_-10", "loc" : [ 0, -10 ], "_id" : "144958:24775288", "distance" : 1111949.2664455874 }\n{ "name" : "10_0", "loc" : [ 10, 0 ], "_id" : "144958:27265656", "distance" : 1111949.2664455874 }\n{ "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "distance" : 1111949.2664455874 }\n__#3__

If you have more then one geo-spatial index, you can use the `geo` operator to select a particular index. 




<b>select()</b>

The "select" operator finds all documents which match a given example.

MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING 




<b>skip(<em>number</em>)</b>

Skips the first <em>number</em> documents.

    avocado> db.five.all();\n{ "doc" : 2, "_id" : "5961858:7272578" }\n{ "doc" : 4, "_id" : "5961858:7403650" }\n{ "doc" : 3, "_id" : "5961858:7338114" }\n{ "doc" : 1, "_id" : "5961858:7207042" }\n{ "doc" : 5, "_id" : "5961858:7469186" }\n\navocado> db.five.all().skip(2);\n{ "doc" : 3, "_id" : "5961858:7338114" }\n{ "doc" : 1, "_id" : "5961858:7207042" }\n{ "doc" : 5, "_id" : "5961858:7469186" }\n__#3__ 




<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>)</b>

This will find all documents with in a given radius around the coordinate (<em>latitiude</em>, <em>longitude</em>). The returned list is unsorted.

    avocado> db.geo.drop();\ntrue\n\navocado> db.geo.ensureGeoIndex("loc");\n162534834\n\navocado> for (i = -90;  i <= 90;  i += 10) \n.......>   for (j = -180; j <= 180; j += 10)\n.......>     db.geo.save({ name : "Name" + i + "-" + j,\n.......>                   loc: [ i, j ] });\n\navocado> db.geo.count();\n357\n\n\navocado> db.geo.within(0, 0, 5 * 1000 * 1000)\n{ "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900" }\n{ "name" : "Name0--10", "loc" : [ 0, -10 ], "_id" : "162972:24542364" }\n.\n.\n{ "name" : "Name-10--20", "loc" : [ -10, -20 ], "_id" : "162972:22051996" }\n{ "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772" }\n...more results...\n\navocado> db.geo.near(0,0).count();\n69\n__#3__

If you need the distance as well, then you can use

<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>).distance()</b>

This will add an attribute `_distance` to all documents returned, which contains the distance between the given point and the document in meter.

    avocado> db.geo.within(0,0,5 * 1000 * 1000).distance();\n{ "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900", "_distance" : 0 }\n{ "name" : "Name10-0", "loc" : [ 10, 0 ], "_id" : "162972:27032732", "_distance" : 1111949.2664455874 }\n.\n.\n{ "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772", "_distance" : 2476171.4106209576 }\n{ "name" : "Name20--10", "loc" : [ 20, -10 ], "_id" : "162972:29392028", "_distance" : 2476171.4106209576 }\n...more results...\n__#3__

<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

    avocado> db.geo.within(0,0,5 * 1000 * 1000).distance("my_distance");\n{ "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900", "my_distance" : 0 }\n{ "name" : "Name10-0", "loc" : [ 10, 0 ], "_id" : "162972:27032732", "my_distance" : 1111949.2664455874 }\n.\n.\n{ "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772", "my_distance" : 2476171.4106209576 }\n{ "name" : "Name20--10", "loc" : [ 20, -10 ], "_id" : "162972:29392028", "my_distance" : 2476171.4106209576 }\n...more results...\n__#3__

If you have more then one geo-spatial index, you can use the `geo` operator to select a particular index. 




### Query Execution Functions

<b>count()</b>

The `count` operator counts the number of document in the result set and returns that number. The `count` operator ignores any limits and returns the total number of documents found.

    avocado> db.five.all().count();\n5\n\navocado> var cursor = db.five.all();\n\navocado> cursor.next();\n{ "doc" : 2, "_id" : "5961858:7272578" }\n\navocado> cursor.count();\n5\n__#3__

<b>count(`true`)</b>

If the result set was limited by the `limit` operator or documents were skiped using the `skip` operator, the `count` operator with argument `true` will use the number of elements in the final result set - after applying `limit` and `skip`.

    avocado> cursor.count();\n5\navocado> db.five.limit(1).count();\n5\navocado> db.five.limit(1).count(true);\n1\n__#3__ 




<b>explain()</b>

In order to optimise queries you need to know how the storage engine executed that type of query. You can use the `explain` operator to see how a query was executed.

    > toJson(db.examples.all().explain(), true);\n{\n  "cursor" : "query>collection",\n  "scannedIndexEntries" : 0,\n  "scannedDocuments" : 87,\n  "matchedDocuments" : 33,\n  "runtime" : 0.017073869705200195,\n  "query" : {\n    "type" : "collection",\n    "collection" : "examples"\n  }\n}\n\n> toJson(db.examples.all().document("9496015:11126645").explain(), true);\n{\n  "cursor" : "query>primary",\n  "scannedIndexEntries" : 1,\n  "scannedDocuments" : 0,\n  "matchedDocuments" : 1,\n  "runtime" : 0.003036022186279297,\n  "query" : {\n    "type" : "document",\n    "identfier" : 11126645,\n    "collection" : "examples"\n  }\n}\n\n> toJson(db.examples.all().limit(100).document("9496015:11126645").explain(), true);\n{\n  "cursor" : "query>collection>limit>full-scan[document]",\n  "scannedIndexEntries" : 0,\n  "scannedDocuments" : 88,\n  "matchedDocuments" : 67,\n  "runtime" : 0.04597210884094238,\n  "query" : {\n    "type" : "document",\n    "identfier" : 11126645,\n    "operand" : {\n      "type" : "limit",\n      "limit" : 100,\n      "operand" : {\n        "type" : "collection",\n        "collection" : "examples"\n      }\n    }\n  }\n}\n__#3__

The `explain` operator returns an object with the following attributes.

* cursor: describes how the result set was computed.
* scannedIndexEntries: how many index entries were scanned
* scannedDocuments: how many documents were scanned
* matchedDocuments: the sum of all matched documents in each step
* runtime: the runtime in seconds 






<b>hasNext()</b>

The `hasNext` operator returns `true`, if the cursor still has documents. In this case the next document can be accessed using the `next` operator, which will advance the cursor.

    avocado> var x = db.examples.all().next();\n\navocado> db.examples.document(x._id);\n{ "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }\n__#3__ 




<b>next()</b>

If the `hasNext` operator returns `true`, if the cursor still has documents. In this case the next document can be accessed using the `next` operator, which will advance the cursor.

    avocado> var x = db.examples.all().next();\n\navocado> db.examples.document(x._id);\n{ "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }\n__#3__ 




<b>show()</b>

Shows the representation of the query.

MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING 




## Global Functions

<b>fromJson(<em>string</em>)</b>

Converts a string representation of a JSON object into a JavaScript object.

    avocado> fromJson("{ \\"a\\" : true, \\"b\\" : [ 1, 2, 3 ] }");\n{ "a" : true, "b" : [ 1, 2, 3 ] }\n__#3__ 




<b>logLevel()</b>

Returns the current log-level as string.

    avocado> logLevel();\n"info"\n__#3__

<b>logLevel(level)</b>

Changes the current log-level. Valid log-level are:

* fatal
* error
* warning
* info
* debug
* trace



    avocado> logLevel("debug");\n"debug"\n__#3__ 




<b>output(string1, string2, string3, ...)</b>

Outputs the arguments to standard output.

    avocado> output("Hallo", " ", "World", "\\n");\nHallo World\n__#3__ 




<b>print(arg1, arg2, arg3, ...)</b>

Prints the arguments. If an argument is an object having a function print, then this function is called. Otherwise `toJson` is used. After each argument a newline is printed.

    avocado> var a = { "Hallo" : "World" };\n\navocado> var b = { "Hallo" : "World" };\navocado> b.print = function(x) { output(x.Hallo); };\nfunction (x) { output(x.Hallo); }\n\navocado> print(a);\n{ "Hallo" : "World" }\n\navocado> print(b);\nWorld\n\navocado> print(a, b);\n{ "Hallo" : "World" }\nWorld\n__#3__ 










<b>time()</b>

Returns the current time in seconds.

    avocado> time();\n1320574890.733971\n\navocado> time();\n1320574901.318164\n__#3__ 


 

