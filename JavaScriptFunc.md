# JavaScript Functions

## Database Selection

<a href="group__VocBase_1ga60b56e15398204693dc5ac3f674ac13d">db</a>.<em>database</em>

## Database Functions

<tt><b>parameter()</b></tt>

Returns the collection parameter.

    avocado> db.examples.parameter();
    {
     "syncAfterObjects" : 0,
     "syncAfterBytes" : 0,
     "syncAfterTime" : 0,
     "journalSize" : 134217728 
    }

<tt><b>parameter(<em>parameter-array</em>)</b></tt>

Changes the collection parameter.

    avocado> db.examples.parameter({ syncAfterTime : 1 });
    {
     "syncAfterObjects" : 0,
     "syncAfterBytes" : 0,
     "syncAfterTime" : 1,
     "journalSize" : 134217728
    }

### Database Document Functions

<tt><b>delete(<em>document-identifier</em>)</b></tt>

Deletes a document with a given document identifier. If the document
does not exists, then <tt>false</tt> is returned. If the document
existed and was deleted, then <tt>true</tt> is returned. An exception is
thrown in case of an error.

    eavocado> id = db.examples.save({ hallo : "world" });
    "148759:4083274"

    avocado> db.examples.document(id);
    { "hallo" : "world", "_id" : "148759:4083274" }

    avocado> db.examples.delete(id);
    true

    avocado> db.examples.document(id);

    avocado> db.examples.delete(id);
    false

    avocado> db.examples.delete("emil");
    (shell):1: expecting a document identifier
    db.examples.delete("emil");
                ^

<tt><b>replace(<em>document-identifier</em>, <em>document</em>)</b></tt>

Replaces an existing document. The <em>document-identifier</em> must
point to a document in the current collection. This document is than
replaced with the value given as second argument and the
<em>document-identifier</em> is returned.

    avocado> id = db.examples.save({ Hallo : "World" });
    "148759:5437094"

    avocado> db.examples.document(id);
    { "Hallo" : "World", "_id" : "148759:5437094" }

    avocado> db.examples.replace(id, { Hallo : "You" });
    5437094

    avocado> db.examples.document(id);
    { "Hallo" : "You", "_id" : "148759:5437094" }

<tt><b>save(<em>document</em>)</b></tt>

Saves a new document and returns the document-identifier.

    avocado> id = db.examples.save({ Hallo : "World" });
    "148759:5437094"

    avocado> db.examples.document(id);
    { "Hallo" : "World", "_id" : "148759:5437094" }

<tt><b>save(<em>from</em>, <em>to</em>, <em>document</em>)</b></tt>

Saves a new edge and returns the document-identifier. <em>from</em> and
<em>to</em> must be documents or document references.

    avocado> id = db.examples.save({ Hallo : "World" });
    "148759:5437094"

    avocado> db.examples.document(id);
    { "Hallo" : "World", "_id" : "148759:5437094" }

### Database Index Functions

<tt><b>dropIndex(<em>index-identifier</em>)</b></tt>

Drops the index. If the index does not exists, then <tt>false</tt> is
returned. If the index existed and was dropped, then <tt>true</tt> is
returned.

    avocado> db.examples.ensureGeoIndex("location");
    4545321

    avocado> db.examples.getIndexes();
    [ { "iid" : 4545321, "type" : "geo", "location" : "location" } ]

    avocado> db.examples.dropIndex(4545321);
    true

    avocado> db.examples.getIndexes();
    []

    avocado> db.examples.dropIndex(4545321);
    false

<tt><b>ensureGeoIndex(<em>location</em>)</b></tt>

Creates a geo-spatial index on all documents using <em>location</em> as
path to the coordinates. The value of the attribute must be a list with
at least two double values. The list must contain the latitiude (first
value) and the longitude (second value). All documents, which do not
have the attribute path or with value that are not suitable, are
ignored.

In case that the index was successfully created, the index indetifier is
returned.

    avocado> db.geo.drop();
    true

    avocado> db.geo.ensureGeoIndex("loc");
    162534834

    avocado> for (i = -90;  i <= 90;  i += 10) 
    .......>   for (j = -180; j <= 180; j += 10)
    .......>     db.geo.save({ name : "Name" + i + "-" + j,
    .......>                   loc: [ i, j ] });

    avocado> db.geo.count();
    357

    avocado> db.geo.near(0,0);
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900" }
    { "name" : "Name0-10", "loc" : [ 0, 10 ], "_id" : "162972:24673436" }
    .
    .
    { "name" : "Name-20--10", "loc" : [ -20, -10 ], "_id" : "162972:19692700" }
    { "name" : "Name-10--20", "loc" : [ -10, -20 ], "_id" : "162972:22051996" }
    ...more results...

    avocado> db.geo.near(0,0).count();
    100

<tt><b>ensureGeoIndex(<em>location</em>, <tt>true</tt>)</b></tt>

As above which the exception, that the order within the list is
longitude followed by latitiude. This corresponds to the format
described in

<tt><b>ensureGeoIndex(<em>latitiude</em>, <em>longitude</em>)</b></tt>

Creates a geo-spatial index on all documents using <em>latitiude</em>
and <em>longitude</em> as paths the latitiude and the longitude. The
value of the attribute <em>latitiude</em> and of the attribute
<em>longitude</em> must a double. All documents, which do not have the
attribute paths or which values are not suitable, are ignored.

In case that the index was successfully created, the index indetifier is
returned.

    avocado> db.geo2.drop();
    true

    avocado> db.geo2.ensureGeoIndex("location.latitude", "location.longitude");
    23735273

    avocado> for (i = -90;  i <= 90;  i += 10) 
    .......>   for (j = -180; j <= 180; j += 10)
    .......>     db.geo2.save({ name : "Name" + i + "-" + j,
    .......>                    location: { latitude : i,
    .......>                                longitude : j } });

    avocado> db.geo2.near(0,0);
    { "location" : { "latitude" : 0, "longitude" : 0 },
      "name" : "Name0-0", 
      "_id" : "48956356:73466820" }
    { "location" : { "latitude" : 0, "longitude" : -10 },
      "name" : "Name0--10",
      "_id" : "48956356:73401284" }
    .
    .
    { "location" : { "latitude" : 20, "longitude" : -10 },
      "name" : "Name20--10",
      "_id" : "48956356:75891652" }
    { "location" : { "latitude" : 10, "longitude" : 20 },
      "name" : "Name10-20",
      "_id" : "48956356:74843076" }
    ...more results...

<tt><b>getIndexes()</b></tt>

Returns a list of all indexes defined for the collection.

    avocado> db.examples.getIndexes();
    [
     { "iid" : 4701883, "type" : "geo", "location" : "work" },
     { "iid" : 4545321, "type" : "geo", "location" : "home" }
    ]

## Query Functions

### Query Building Functions

<tt><b>all()</b></tt>

Selects all documents of a collection and returns a cursor.

    avocado> db.five.save({ doc : 1 })
    "5961858:7207042"
    avocado> db.five.save({ doc : 2 });
    "5961858:7272578"
    avocado> db.five.save({ doc : 3 });
    "5961858:7338114"
    avocado> db.five.save({ doc : 4 });
    "5961858:7403650"
    avocado> db.five.save({ doc : 5 });
    "5961858:7469186"

    avocado> db.five.all();
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

<tt><b>distance()</b></tt>

Aguments the result-set of a <tt>near</tt> or <tt>within</tt> query with
the distance between the document and the given point. The distance is
returned in an attribute <tt>\_distance</tt>. This is the distance in
meters.

    avocado> db.geo.ensureGeoIndex("loc");
    162534834

    avocado> for (i = -90;  i <= 90;  i += 10) 
    .......>   for (j = -180; j <= 180; j += 10)
    .......>     db.geo.save({ name : "Name" + i + "-" + j,
    .......>                   loc: [ i, j ] });

    avocado> db.geo.near(0,0).distance();
    { "name" : "0_0",
      "loc" : [ 0, 0 ],
      "_id" : "144958:24840824", "_distance" : 0 }
    { "name" : "0_10",
      "loc" : [ 0, 10 ],
      "_id" : "144958:24906360",
      "_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "-20_-10",
      "loc" : [ -20, -10 ],
      "_id" : "144958:19925624",
      "_distance" : 2476171.4106209576 }
    { "name" : "-10_-20",
      "loc" : [ -10, -20 ], 
      "_id" : "144958:22284920",
      "_distance" : 2476171.4106209576 }
    ...more results...

<tt><b>distance(<em>name</em>)</b></tt>

Same as above, with the exception, that the distance is returned in an
attribute called <em>name</em>.

    avocado> db.geo.near(0,0).distance("name");
    { "name" : "0_0",
      "loc" : [ 0, 0 ],
      "_id" : "144958:24840824",
      "name" : 0 }
    { "name" : "0_10",
      "loc" : [ 0, 10 ],
      "_id" : "144958:24906360",
      "name" : 1111949.2664455874 }
    .
    .
    { "name" : "-20_-10",
      "loc" : [ -20, -10 ],
      "_id" : "144958:19925624",
      "name" : 2476171.4106209576 }
    { "name" : "-10_-20",
      "loc" : [ -10, -20 ], 
      "_id" : "144958:22284920",
      "name" : 2476171.4106209576 }
    ...more results...

<tt><b>document(<em>document-identifier</em>)</b></tt>

The <tt>document</tt> operator finds a document given it's identifier.
It returns the empty result set or a result set containing the document
with document identifier <em>document-identifier</em>.

    avocado> var x = db.examples.all().next();

    avocado> db.examples.document(x._id);
    { "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }

<tt><b>geo(<em>location</em>)</b></tt>

The next <tt>near</tt> operator will use the specific geo-spatial index.

<tt><b>geo(<em>location</em>, <tt>true</tt>)</b></tt>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific
geo-spatial index.

<tt><b>geo(<em>latitiude</em>, <em>longitude</em>)</b></tt>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific
geo-spatial index.

Assume you have a location stored as list in the attribute <tt>home</tt>
and a destination stored in the attribute <tt>work</tt>. Than you can
use the <tt>geo</tt> operator to select, which coordinates to use in a
near query.

    avocado> db.complex.drop()
    true

    avocado> for (i = -90;  i <= 90;  i += 10)
    .......>   for (j = -180;  j <= 180;  j += 10) 
    .......>     db.complex.save({ name : "Name_" + i + "_" + j, 
    .......>                       home : [ i, j ], 
    .......>                       work : [ -i, -j ] });

    avocado> db.complex.near(0, 170).limit(5);
    encountered error while printing: cannot locate suitable geo index

    avocado> db.complex.ensureGeoIndex("position");
    avocado> db.complex.near(0, 170).limit(5);
    { "name" : "Name_0_170", "home" : [ 0, 170 ], "work" : [ 0, -170 ], "_id" : "..." }
    { "name" : "Name_0_180", "home" : [ 0, 180 ], "work" : [ 0, -180 ], "_id" : "..." }
    { "name" : "Name_10_170", "home" : [ 10, 170 ], "work" : [ -10, -170 ], "_id" : "..." }
    { "name" : "Name_-10_170", "home" : [ -10, 170 ], "work" : [ 10, -170 ], "_id" : "..." }
    { "name" : "Name_0_-180", "home" : [ 0, -180 ], "work" : [ 0, 180 ], "_id" : "..." }

    avocado> db.complex.geo("work").near(0, 170).limit(5);
    encountered error while printing: cannot locate suitable geo index

    avocado> db.complex.ensureGeoIndex("work");
    avocado> db.complex.geo("work").near(0, 170).limit(5);
    { "name" : "Name_0_-170", "home" : [ 0, -170 ], "work" : [ 0, 170 ], "_id" : "..." }
    { "name" : "Name_0_-180", "home" : [ 0, -180 ], "work" : [ 0, 180 ], "_id" : "..." }
    { "name" : "Name_-10_-170", "home" : [ -10, -170 ], "work" : [ 10, 170 ], "_id" : "..." }
    { "name" : "Name_10_-170", "home" : [ 10, -170 ], "work" : [ -10, 170 ], "_id" : "..." }
    { "name" : "Name_0_180", "home" : [ 0, 180 ], "work" : [ 0, -180 ], "_id" : "..." }

<tt><b>limit(<em>number</em>)</b></tt>

Limits a result to the first <em>number</em> documents. Specifying a
limit of <tt>0</tt> returns no documents at all. If you do not need a
limit, just do not add the limit operator. If you specifiy a negtive
limit of <tt>-n</tt>, this will return the last <tt>n</tt> documents
instead.

    avocado> db.five.all();
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

    avocado> db.five.all().limit(2);
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }

    avocado> db.five.all().limit(-2);
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

<tt><b>near(<em>latitiude</em>, <em>longitude</em>)</b></tt>

This will find at most 100 documents near the coordinate
(<em>latitiude</em>, <em>longitude</em>). The returned list is sorted
according to the distance, with the nearest document coming first.

    avocado> db.geo.drop();
    true

    avocado> db.geo.ensureGeoIndex("loc");
    162534834

    avocado> for (i = -90;  i <= 90;  i += 10) 
    .......>   for (j = -180; j <= 180; j += 10)
    .......>     db.geo.save({ name : "Name" + i + "-" + j,
    .......>                   loc: [ i, j ] });

    avocado> db.geo.count();
    357

    avocado> db.geo.near(0,0);
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900" }
    { "name" : "Name0-10", "loc" : [ 0, 10 ], "_id" : "162972:24673436" }
    .
    .
    { "name" : "Name-20--10", "loc" : [ -20, -10 ], "_id" : "162972:19692700" }
    { "name" : "Name-10--20", "loc" : [ -10, -20 ], "_id" : "162972:22051996" }
    ...more results...

    avocado> db.geo.near(0,0).count();
    100

If you need the distance as well, then you can use

<tt><b>near(<em>latitiude</em>, <em>longitude</em>).distance()</b></tt>

This will add an attribute <tt>\_distance</tt> to all documents
returned, which contains the distance between the given point and the
document in meter.

    avocado> db.geo.near(0,0).distance();
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "_distance" : 0 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "_distance" : 2476171.4106209576 }
    { "name" : "-10_-20", "loc" : [ -10, -20 ], "_id" : "144958:22284920", "_distance" : 2476171.4106209576 }
    ...more results...

<tt><b>near(<em>latitiude</em>,
<em>longitude</em>).distance(<em>name</em>)</b></tt>

This will add an attribute <em>name</em> to all documents returned,
which contains the distance between the given point and the document in
meter.

    avocado> db.geo.near(0,0).distance("my_distance");
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "my_distance" : 0 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "my_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "20_10", "loc" : [ 20, 10 ], "_id" : "144958:29756024", "my_distance" : 2476171.4106209576 }
    { "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "my_distance" : 2476171.4106209576 }
    ...more results...

<tt><b>near(<em>latitiude</em>,
<em>longitude</em>).limit(<em>count</em>)</b></tt>

Limits the result to <em>count</em> documents. Note that <em>count</em>
can be more than 100. To get less or more than 100 documents with
distances, use

<tt><b>near(<em>latitiude</em>,
<em>longitude</em>).distance().limit(<em>count</em>)</b></tt>

This will return the first <em>count</em> documents together with their
distances in meters.

    avocado> db.geo.near(0,0).limit(5);
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824" }
    { "name" : "-10_0", "loc" : [ -10, 0 ], "_id" : "144958:22415992" }
    { "name" : "0_-10", "loc" : [ 0, -10 ], "_id" : "144958:24775288" }
    { "name" : "10_0", "loc" : [ 10, 0 ], "_id" : "144958:27265656" }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360" }
    avocado> db.geo.near(0,0).limit(5).distance();
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "_distance" : 0 }
    { "name" : "-10_0", "loc" : [ -10, 0 ], "_id" : "144958:22415992", "_distance" : 1111949.2664455874 }
    { "name" : "0_-10", "loc" : [ 0, -10 ], "_id" : "144958:24775288", "_distance" : 1111949.2664455874 }
    { "name" : "10_0", "loc" : [ 10, 0 ], "_id" : "144958:27265656", "_distance" : 1111949.2664455874 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "_distance" : 1111949.2664455874 }
    avocado> db.geo.near(0,0).distance("distance").limit(5)
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "distance" : 0 }
    { "name" : "-10_0", "loc" : [ -10, 0 ], "_id" : "144958:22415992", "distance" : 1111949.2664455874 }
    { "name" : "0_-10", "loc" : [ 0, -10 ], "_id" : "144958:24775288", "distance" : 1111949.2664455874 }
    { "name" : "10_0", "loc" : [ 10, 0 ], "_id" : "144958:27265656", "distance" : 1111949.2664455874 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "distance" : 1111949.2664455874 }

If you have more then one geo-spatial index, you can use the
<tt>geo</tt> operator to select a particular index.

<tt><b>select()</b></tt>

The "select" operator finds all documents which match a given example.

MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING
MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING

<tt><b>skip(<em>number</em>)</b></tt>

Skips the first <em>number</em> documents.

    avocado> db.five.all();
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

    avocado> db.five.all().skip(2);
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

<tt><b>within(<em>latitiude</em>, <em>longitude</em>,
<em>radius</em>)</b></tt>

This will find all documents with in a given radius around the
coordinate (<em>latitiude</em>, <em>longitude</em>). The returned list
is unsorted.

    avocado> db.geo.drop();
    true

    avocado> db.geo.ensureGeoIndex("loc");
    162534834

    avocado> for (i = -90;  i <= 90;  i += 10) 
    .......>   for (j = -180; j <= 180; j += 10)
    .......>     db.geo.save({ name : "Name" + i + "-" + j,
    .......>                   loc: [ i, j ] });

    avocado> db.geo.count();
    357


    avocado> db.geo.within(0, 0, 5 * 1000 * 1000)
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900" }
    { "name" : "Name0--10", "loc" : [ 0, -10 ], "_id" : "162972:24542364" }
    .
    .
    { "name" : "Name-10--20", "loc" : [ -10, -20 ], "_id" : "162972:22051996" }
    { "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772" }
    ...more results...

    avocado> db.geo.near(0,0).count();
    69

If you need the distance as well, then you can use

<tt><b>within(<em>latitiude</em>, <em>longitude</em>,
<em>radius</em>).distance()</b></tt>

This will add an attribute <tt>\_distance</tt> to all documents
returned, which contains the distance between the given point and the
document in meter.

    avocado> db.geo.within(0,0,5 * 1000 * 1000).distance();
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900", "_distance" : 0 }
    { "name" : "Name10-0", "loc" : [ 10, 0 ], "_id" : "162972:27032732", "_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772", "_distance" : 2476171.4106209576 }
    { "name" : "Name20--10", "loc" : [ 20, -10 ], "_id" : "162972:29392028", "_distance" : 2476171.4106209576 }
    ...more results...

<tt><b>within(<em>latitiude</em>, <em>longitude</em>,
<em>radius</em>).distance(<em>name</em>)</b></tt>

This will add an attribute <em>name</em> to all documents returned,
which contains the distance between the given point and the document in
meter.

    avocado> db.geo.within(0,0,5 * 1000 * 1000).distance("my_distance");
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900", "my_distance" : 0 }
    { "name" : "Name10-0", "loc" : [ 10, 0 ], "_id" : "162972:27032732", "my_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772", "my_distance" : 2476171.4106209576 }
    { "name" : "Name20--10", "loc" : [ 20, -10 ], "_id" : "162972:29392028", "my_distance" : 2476171.4106209576 }
    ...more results...

If you have more then one geo-spatial index, you can use the
<tt>geo</tt> operator to select a particular index.

### Query Execution Functions

<tt><b>count()</b></tt>

The <tt>count</tt> operator counts the number of document in the result
set and returns that number. The <tt>count</tt> operator ignores any
limits and returns the total number of documents found.

    avocado> db.five.all().count();
    5

    avocado> var cursor = db.five.all();

    avocado> cursor.next();
    { "doc" : 2, "_id" : "5961858:7272578" }

    avocado> cursor.count();
    5

<tt><b>count(<tt>true</tt>)</b></tt>

If the result set was limited by the <tt>limit</tt> operator or
documents were skiped using the <tt>skip</tt> operator, the
<tt>count</tt> operator with argument <tt>true</tt> will use the number
of elements in the final result set - after applying <tt>limit</tt> and
<tt>skip</tt>.

    avocado> cursor.count();
    5
    avocado> db.five.limit(1).count();
    5
    avocado> db.five.limit(1).count(true);
    1

<tt><b>explain()</b></tt>

In order to optimise queries you need to know how the storage engine
executed that type of query. You can use the <tt>explain</tt> operator
to see how a query was executed.

    > toJson(db.examples.all().explain(), true);
    {
      "cursor" : "query>collection",
      "scannedIndexEntries" : 0,
      "scannedDocuments" : 87,
      "matchedDocuments" : 33,
      "runtime" : 0.017073869705200195,
      "query" : {
        "type" : "collection",
        "collection" : "examples"
      }
    }

    > toJson(db.examples.all().document("9496015:11126645").explain(), true);
    {
      "cursor" : "query>primary",
      "scannedIndexEntries" : 1,
      "scannedDocuments" : 0,
      "matchedDocuments" : 1,
      "runtime" : 0.003036022186279297,
      "query" : {
        "type" : "document",
        "identfier" : 11126645,
        "collection" : "examples"
      }
    }

    > toJson(db.examples.all().limit(100).document("9496015:11126645").explain(), true);
    {
      "cursor" : "query>collection>limit>full-scan[document]",
      "scannedIndexEntries" : 0,
      "scannedDocuments" : 88,
      "matchedDocuments" : 67,
      "runtime" : 0.04597210884094238,
      "query" : {
        "type" : "document",
        "identfier" : 11126645,
        "operand" : {
          "type" : "limit",
          "limit" : 100,
          "operand" : {
            "type" : "collection",
            "collection" : "examples"
          }
        }
      }
    }

The <tt>explain</tt> operator returns an object with the following
attributes.

<ul><li>
cursor: describes how the result set was computed.
</li><li>
scannedIndexEntries: how many index entries were scanned
</li><li>
scannedDocuments: how many documents were scanned
</li><li>
matchedDocuments: the sum of all matched documents in each step
</li><li>
runtime: the runtime in seconds
</li></ul>





<tt><b>hasNext()</b></tt>

The <tt>hasNext</tt> operator returns <tt>true</tt>, if the cursor still
has documents. In this case the next document can be accessed using the
<tt>next</tt> operator, which will advance the cursor.

    avocado> var x = db.examples.all().next();

    avocado> db.examples.document(x._id);
    { "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }

<tt><b>next()</b></tt>

If the <tt>hasNext</tt> operator returns <tt>true</tt>, if the cursor
still has documents. In this case the next document can be accessed
using the <tt>next</tt> operator, which will advance the cursor.

    avocado> var x = db.examples.all().next();

    avocado> db.examples.document(x._id);
    { "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }

<tt><b>nextRef()</b></tt>

If the <tt>hasNext</tt> operator returns <tt>true</tt>, if the cursor
still has documents. In this case the next document reference can be
accessed using the <tt>nextRef</tt> operator, which will advance the
cursor.

    avocado> var x = db.examples.all().next();

    avocado> db.examples.document(x._id);
    { "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }

<tt><b>show()</b></tt>

Shows the representation of the query.

MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING

## Global Functions

<tt><b>fromJson(<em>string</em>)</b></tt>

Converts a string representation of a JSON object into a JavaScript
object.

    avocado> fromJson("{ \\"a\\" : true, \\"b\\" : [ 1, 2, 3 ] }");
    { "a" : true, "b" : [ 1, 2, 3 ] }

<tt><b>toJson(<em>object</em>, <em>useNewLine</em>)</b></tt>

The representation of a JSON object as string. If <em>useNewLine</em> is
true, then new-lines are used to format the output in a nice way.

<tt><b>logLevel()</b></tt>

Returns the current log-level as string.

    avocado> logLevel();
    "info"

<tt><b>logLevel(<em>level</em>)</b></tt>

Changes the current log-level. Valid log-level are:

<ul><li>
fatal
</li><li>
error
</li><li>
warning
</li><li>
info
</li><li>
debug
</li><li>
trace
</li></ul>


    avocado> logLevel("debug");
    "debug"

<tt><b>output(<em>string1</em>, <em>string2</em>, <em>string3</em>,
...)</b></tt>

Outputs the arguments to standard output.

    avocado> output("Hallo", " ", "World", "\\n");
    Hallo World

<tt><b>print(<em>arg1</em>, <em>arg2</em>, <em>arg3</em>, ...)</b></tt>

Prints the arguments. If an argument is an object having a function
print, then this function is called. Otherwise <tt>toJson</tt> is used.
After each argument a newline is printed.

    avocado> var a = { "Hallo" : "World" };

    avocado> var b = { "Hallo" : "World" };
    avocado> b.print = function(x) { output(x.Hallo); };
    function (x) { output(x.Hallo); }

    avocado> print(a);
    { "Hallo" : "World" }

    avocado> print(b);
    World

    avocado> print(a, b);
    { "Hallo" : "World" }
    World

<tt><b>processCsvFile(<em>filename</em>, <em>callback</em>)</b></tt>

Processes a CSV file. The <em>callback</em> function is called for line
in the file. The seperator is <tt>,</tt> and the quote is <tt>"</tt>.

Create the input file <tt>csv.txt</tt>

    hallo;world;1;2;false
    hugo;egon;one;two;1

If you use <tt>processCsvFile</tt> on this file, you get

    avocado> processCsvFile("csv.txt", function(line, pos) { output(pos, ": ", line, "\\n"); });
    0: hallo;world;1;2;false
    1: hugo;egon;one;two;1

<tt><b>processCsvFile(<em>filename</em>, <em>callback</em>,
<em>options</em>)</b></tt>

Processes a CSV file. The <em>callback</em> function is called for line
in the file. The <em>options</em> argument must be an object. The value
of <tt>seperator</tt> sets the seperator character and <tt>quote</tt>
the quote character.

<tt><b>processJsonFile(<em>filename</em>, <em>callback</em>)</b></tt>

Processes a JSON file. The file must contain the JSON objects each on
its own line. The <em>callback</em> function is called for each object.

Create the input file <tt>json.txt</tt>

    { "a" : 1, "b" : false }
    { "a" : 2, "c" : true }

If you use <tt>processJsonFile</tt> on this file, you get

    avocado> processJsonFile("json.txt", function(line, pos) { output(pos, ": ", toJson(line), "\\n"); });
    0: { "a" : 1, "b" : false }
    1: { "a" : 2, "c" : true }

<tt><b>time()</b></tt>

Returns the current time in seconds.

    avocado> time();
    1320574890.733971

    avocado> time();
    1320574901.318164
