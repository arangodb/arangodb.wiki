# Geo Coordinates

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
In this case you must give a hint which of indexes should be used in a
query.

<a name="1EnsureGeoIndex"></a>
## Create a Geo-Spatial Index

First create an index.

<b>ensureGeoIndex(<em>location</em>)</b>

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

<b>ensureGeoIndex(<em>location</em>, <tt>true</tt>)</b>

As above which the exception, that the order within the list is
longitude followed by latitiude. This corresponds to the format
described in

[http://geojson.org/geojson-spec.html\#positions](http://geojson.org/geojson-spec.html#positions)

<b>ensureGeoIndex(<em>latitiude</em>, <em>longitude</em>)</b>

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

<a name="1NearOperator"></a>
## The Near Operator

<a name="1WithinOperator"></a>
## The Within Operator

<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>)</b>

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

<a name="1GeoOperator"></a>
## The Geo Operator
