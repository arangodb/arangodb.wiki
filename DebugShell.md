# Debug Shell 

    
The debug shell provides a fluent interface to access the database directly together with a set of support function.

A fluent interface is implemented by using method chaining to relay the instruction context of a subsequent call. The AvocadoDB provides the following methods:


* selection by example


* [geo coordinates](dc/d0e/DebugShell_1GeoFI)


* field selection (aka projection)


* sorting


* cursors


* pagination of the result-set





A complete list of the available JavaScript functions can be found [here](d3/db6/JavaScriptFuncIndex).




## First Steps 

For instance, in order to select all elements of a collection "examples", one can use the `all` operator.



    avocado> db.examples.save( { name : "Meier", first_name : "Hugo", age : 30 } );
    avocado> db.examples.save( { name : "Meier", first_name : "Egon", age : 40 } );
    avocado> db.examples.save( { name : "Meier", first_name : "Alfred", age : 40 } );
    
    > db.examples.all();
    { "age" : 40, "name" : "Meier", "first_name" : "Egon", "_id" : "9496015:10798965" }
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 40, "name" : "Meier", "first_name" : "Alfred", "_id" : "9496015:10864501" }



This will select all documents and prints the first 20 documents. If there are more than 20 documents, then `...more results...` is printed and you can use the variable `it` to access the next 20 document.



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



In the above examples `db.examples.all()` defines a query. Printing that query, executes the query and returns a cursor to the result set. The first 20 documents are printed and the query (resp. cursor) is assigned to the variable `it`.

A cursor can also be queried using `hasNext` and `next`. Calling either of these functions also executes the query, turning it into a cursor.



    avoado> var cursor = db.examples.limit(3);
    
    avoado> for (var i = 0;  cursor.hasNext();  ++i) { print(i + ": " + toJson(cursor.next())); }
    0: { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    1: { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    2: { "age" : 6, "name" : "Name6", "first_name" : "Yes", "_id" : "9496015:11388789" }








## Geo Coordinates 

The AvocadoDB allows to selects documents based on geographic coordinates. In order for this to work, a geo-spatial index must be defined. This index will use a very elaborate algorithm to lookup neighbours that is a magnitude faster than a simple R* index.

In general a geo coordinate is a pair of latitude and longitude. This can either be an list with two elements like `[ -10, +30 ]` (latitude first, followed by longitude) or an object like `{ lon: -10, lat: +30 }`. In order to find all documents within a given radius around a coordinate use the `within` operator. In order to find all documents near a given document use the `near` operator.

It is possible to define more than one geo-spatial index per collection. In this case you must give a hint which of indexes should be used in a query.




### Create a Geo-Spatial Index 

<b>ensureGeoIndex(<em>location</em>)</b>

Creates a geo-spatial index on all documents using <em>location</em> as path to the coordinates. The value of the attribute must be a list with at least two double values. The list must contain the latitiude (first value) and the longitude (second value). All documents, which do not have the attribute path or with value that are not suitable, are ignored.

In case that the index was successfully created, the index indetifier is returned.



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



<b>ensureGeoIndex(<em>location</em>, `true`)</b>

As above which the exception, that the order within the list is longitude followed by latitiude. This corresponds to the format described in

http://geojson.org/geojson-spec.html#positions

<b>ensureGeoIndex(<em>latitiude</em>, <em>longitude</em>)</b>

Creates a geo-spatial index on all documents using <em>latitiude</em> and <em>longitude</em> as paths the latitiude and the longitude. The value of the attribute <em>latitiude</em> and of the attribute <em>longitude</em> must a double. All documents, which do not have the attribute paths or which values are not suitable, are ignored.

In case that the index was successfully created, the index indetifier is returned.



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

 









### The Near Operator 

<b>near(<em>latitiude</em>, <em>longitude</em>)</b>

This will find at most 100 documents near the coordinate (<em>latitiude</em>, <em>longitude</em>). The returned list is sorted according to the distance, with the nearest document coming first.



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

This will add an attribute `_distance` to all documents returned, which contains the distance between the given point and the document in meter.



    avocado> db.geo.near(0,0).distance();
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "_distance" : 0 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "_distance" : 2476171.4106209576 }
    { "name" : "-10_-20", "loc" : [ -10, -20 ], "_id" : "144958:22284920", "_distance" : 2476171.4106209576 }
    ...more results...



<b>near(<em>latitiude</em>, <em>longitude</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.



    avocado> db.geo.near(0,0).distance("my_distance");
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "my_distance" : 0 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "my_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "20_10", "loc" : [ 20, 10 ], "_id" : "144958:29756024", "my_distance" : 2476171.4106209576 }
    { "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "my_distance" : 2476171.4106209576 }
    ...more results...



<b>near(<em>latitiude</em>, <em>longitude</em>).limit(<em>count</em>)</b>

Limits the result to <em>count</em> documents. Note that <em>count</em> can be more than 100. To get less or more than 100 documents with distances, use

<b>near(<em>latitiude</em>, <em>longitude</em>).distance().limit(<em>count</em>)</b>

This will return the first <em>count</em> documents together with their distances in meters.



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



If you have more then one geo-spatial index, you can use the `geo` operator to select a particular index. 









### The Within Operator 

<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>)</b>

This will find all documents with in a given radius around the coordinate (<em>latitiude</em>, <em>longitude</em>). The returned list is unsorted.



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

<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>).distance()</b>

This will add an attribute `_distance` to all documents returned, which contains the distance between the given point and the document in meter.



    avocado> db.geo.within(0,0,5 * 1000 * 1000).distance();
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900", "_distance" : 0 }
    { "name" : "Name10-0", "loc" : [ 10, 0 ], "_id" : "162972:27032732", "_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772", "_distance" : 2476171.4106209576 }
    { "name" : "Name20--10", "loc" : [ 20, -10 ], "_id" : "162972:29392028", "_distance" : 2476171.4106209576 }
    ...more results...



<b>within(<em>latitiude</em>, <em>longitude</em>, <em>radius</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.



    avocado> db.geo.within(0,0,5 * 1000 * 1000).distance("my_distance");
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900", "my_distance" : 0 }
    { "name" : "Name10-0", "loc" : [ 10, 0 ], "_id" : "162972:27032732", "my_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772", "my_distance" : 2476171.4106209576 }
    { "name" : "Name20--10", "loc" : [ 20, -10 ], "_id" : "162972:29392028", "my_distance" : 2476171.4106209576 }
    ...more results...



If you have more then one geo-spatial index, you can use the `geo` operator to select a particular index. 









### The Geo Operator 

<b>geo(<em>location</em>)</b>

The next `near` operator will use the specific geo-spatial index.

<b>geo(<em>location</em>, <em>geoJson</em>)</b>

The next `near` or `within` operator will use the specific geo-spatial index.

<b>geo(<em>latitiude</em>, <em>longitude</em>)</b>

The next `near` or `within` operator will use the specific geo-spatial index.

Assume you have a location stored as list in the attribute `home` and a destination stored in the attribute `work`. Than you can use the `geo` operator to select, which coordinates to use in a near query.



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

 











## The Limit Operator 

If, for example, you display the result of a user search, then you are in general not interested in the completed result set, but only the first 10 documents. In this case, you can the `limit` operator. This operators works like LIMIT in MySQL, it specifies a maximal number of documents to return.



    > db.examples.limit(5);
    { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    { "age" : 6, "name" : "Name6", "first_name" : "Yes", "_id" : "9496015:11388789" }
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 25, "name" : "Name25", "first_name" : "Yes", "_id" : "9496015:12633973" }



Specifying a limit of `0` returns no documents at all. If you do not need a limit, just do not add the limit operator. If you specifiy a negtive limit of `-n`, this will return the last `n` documents instead.



    > db.examples.limit(5).limit(2);
    { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    
    > db.examples.limit(5).limit(-2);
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 25, "name" : "Name25", "first_name" : "Yes", "_id" : "9496015:12633973" }



<b>limit(<em>number</em>)</b>

Limits a result to the first <em>number</em> documents. Specifying a limit of `0` returns no documents at all. If you do not need a limit, just do not add the limit operator. If you specifiy a negtive limit of `-n`, this will return the last `n` documents instead.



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

 









## The Skip Operator 

`skip` used together with `limit` can be used to implement pagination. The `skip` operator skips over the first n documents. So, in order to create result pages with 10 result documents per page, you can use `skip(n * 10).limit(10)` to access the n.th page.



    > n = 0; db.examples.skip(n * 5).limit(5);
    { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    { "age" : 6, "name" : "Name6", "first_name" : "Yes", "_id" : "9496015:11388789" }
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 25, "name" : "Name25", "first_name" : "Yes", "_id" : "9496015:12633973" }
    
    > n = 1; db.examples.skip(n * 5).limit(5);
    { "age" : 27, "name" : "Name27", "first_name" : "Yes", "_id" : "9496015:12765045" }
    { "age" : 29, "name" : "Name29", "first_name" : "Yes", "_id" : "9496015:12896117" }
    { "age" : 0, "name" : "Name0", "first_name" : "Yes", "_id" : "9496015:10995573" }
    { "age" : 40, "name" : "Meier", "first_name" : "Alfred", "_id" : "9496015:10864501" }
    { "age" : 20, "name" : "Name20", "first_name" : "Yes", "_id" : "9496015:12306293" }
    
    > n = 3; db.examples.skip(n * 5).limit(5);
    { "age" : 16, "name" : "Name16", "first_name" : "Yes", "_id" : "9496015:12044149" }
    { "age" : 14, "name" : "Name14", "first_name" : "Yes", "_id" : "9496015:11913077" }
    { "age" : 3, "name" : "Name3", "first_name" : "Yes", "_id" : "9496015:11192181" }
    { "age" : 1, "name" : "Name1", "first_name" : "Yes", "_id" : "9496015:11061109" }
    { "age" : 7, "name" : "Name7", "first_name" : "Yes", "_id" : "9496015:11454325" }



<b>skip(<em>number</em>)</b>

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

 









## The Count Operator 

<b>count()</b>

The `count` operator counts the number of document in the result set and returns that number. The `count` operator ignores any limits and returns the total number of documents found.



    avocado> db.five.all().count();
    5
    
    avocado> var cursor = db.five.all();
    
    avocado> cursor.next();
    { "doc" : 2, "_id" : "5961858:7272578" }
    
    avocado> cursor.count();
    5



<b>count(true)</b>

If the result set was limited by the `limit` operator or documents were skiped using the `skip` operator, the `count` operator with argument `true` will use the number of elements in the final result set - after applying `limit` and `skip`.



    avocado> cursor.count();
    5
    avocado> db.five.limit(1).count();
    5
    avocado> db.five.limit(1).count(true);
    1

 









## The Explain Operator 

<b>explain()</b>

In order to optimise queries you need to know how the storage engine executed that type of query. You can use the `explain` operator to see how a query was executed.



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



The `explain` operator returns an object with the following attributes.


* cursor: describes how the result set was computed.


* scannedIndexEntries: how many index entries were scanned


* scannedDocuments: how many documents were scanned


* matchedDocuments: the sum of all matched documents in each step


* runtime: the runtime in seconds