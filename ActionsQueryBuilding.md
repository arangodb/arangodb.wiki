# Query Building Functions for Actions

The following functions can be used to build the result-set.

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



<a name="1ActionsQueryBuildingAll"></a> <b>all()</b>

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

<a name="1ActionsQueryBuildingDistance"></a> <b>distance()</b>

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

<b>distance(<em>name</em>)</b>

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

<a name="1ActionsQueryBuildingDocument"></a>
<b>document(<em>document-identifier</em>)</b>

The <tt>document</tt> operator finds a document given it's identifier.
It returns the empty result set or a result set containing the document
with document identifier <em>document-identifier</em>.

    avocado> db.examples.all().next();
    { "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }

<a name="1ActionsQueryBuildingGeo"></a> <b>geo(<em>location</em>)</b>

The next <tt>near</tt> operator will use the specific geo-spatial index.

<b>geo(<em>location</em>, <tt>true</tt>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific
geo-spatial index.

<b>geo(<em>latitiude</em>, <em>longitude</em>)</b>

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

<a name="1ActionsQueryBuildingLimit"></a> <b>limit(<em>number</em>)</b>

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

<a name="1ActionsQueryBuildingNear"></a> <b>near(<em>latitiude</em>,
<em>longitude</em>)</b>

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

<b>near(<em>latitiude</em>, <em>longitude</em>).distance()</b>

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

<b>near(<em>latitiude</em>,
<em>longitude</em>).distance(<em>name</em>)</b>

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

<b>near(<em>latitiude</em>,
<em>longitude</em>).limit(<em>count</em>)</b>

Limits the result to <em>count</em> documents. Note that <em>count</em>
can be more than 100. To get less or more than 100 documents with
distances, use

<b>near(<em>latitiude</em>,
<em>longitude</em>).distance().limit(<em>count</em>)</b>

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

<a name="1ActionsQueryBuildingSelect"></a> <b>select()</b>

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

<a name="1ActionsQueryBuildingSkip"></a> <b>skip(<em>number</em>)</b>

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

<a name="1ActionsQueryBuildingWithin"></a> <b>within(<em>latitiude</em>,
<em>longitude</em>, <em>radius</em>)</b>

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

<b>within(<em>latitiude</em>, <em>longitude</em>,
<em>radius</em>).distance()</b>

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

<b>within(<em>latitiude</em>, <em>longitude</em>,
<em>radius</em>).distance(<em>name</em>)</b>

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
