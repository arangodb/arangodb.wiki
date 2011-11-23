\n    \n    
= Debug Shell =
\n    \nThe debug shell provides a fluent interface to access the database directly together with a set of support function.<br>A fluent interface is implemented by using method chaining to relay the instruction context of a subsequent call. The AvocadoDB provides the following methods:<br>\n
*selection by example
*[[dc/d0e/DebugShell_1GeoFI|geo coordinates]]
*field selection (aka projection)
*sorting
*cursors
*pagination of the result-set\n
\n
== First Steps ==
\nFor instance, in order to select all elements of a collection "examples", one can use the "all()" operator.<br>

    avocado> db.examples.save( { name : "Meier", first_name : "Hugo", age : 30 } );
    avocado> db.examples.save( { name : "Meier", first_name : "Egon", age : 40 } );
    avocado> db.examples.save( { name : "Meier", first_name : "Alfred", age : 40 } );
    
    > db.examples.all();
    { "age" : 40, "name" : "Meier", "first_name" : "Egon", "_id" : "9496015:10798965" }
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 40, "name" : "Meier", "first_name" : "Alfred", "_id" : "9496015:10864501" }

<br>This will select all documents and prints the first 20 documents. If there are more than 20 documents, then "...more results..." is printed and you can use the variable "it" to access the next 20 document.<br>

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

<br>In the above examples "db.examples.all()" defines a query. Printing that query, executes the query and returns a cursor to the result set. The first 20 documents are printed and the query (resp. cursor) is assigned to the variable "it".<br>A cursor can also be queried using "hasNext()" and "next()". Calling either of these functions also executes the query, turning it into a cursor.<br>

    avoado> var cursor = db.examples.limit(3);
    
    avoado> for (var i = 0;  cursor.hasNext();  ++i) { print(i + ": " + toJson(cursor.next())); }
    0: { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    1: { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    2: { "age" : 6, "name" : "Name6", "first_name" : "Yes", "_id" : "9496015:11388789" }


\n
\n
== Geo Coordinates ==
\nThe AvocadoDB allows to selects documents based on geographic coordinates. In order for this to work a geo-spatial index must be defined. This index will use a very elaborate algorithm to lookup neighbours that is a magnitude faster than a simple R* index.<br>In general a geo coordinate is a pair of latitude and longitude. This can either be an list with two elements like "[ -10, +30 ]" (latitude first, followed by longitude) or an object like "{ lon: -10, lat: +30 }". In order to find all documents within a given radius around a coordinate use the [[dc/d0e/DebugShell_1WithinFI|within()]] operator. In order to find all documents near a given document use the [[dc/d0e/DebugShell_1NearFI|near()]] operator.<br>It is possible to define more than one geo-spatial index per collection. In this case you must give a hint which of indexes should be used in a query.
\n
=== Create a Geo-Spatial Index ===
\n<br>
'''<tt>ensureGeoIndex( ''location'' )</tt>'''
<br>Creates a geo-spatial index on all documents using  ''location''  as path to the coordinates. The value of the attribute must be a list with at least two double values. The list must contain the latitiude (first value) and the longitude (second value). All documents, which do not have the attribute path or with value that are not suitable, are ignored.<br>In case that the index was successfully created, the index indetifier is returned.<br>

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

<br>
'''<tt>ensureGeoIndex( ''location'' ,  ''geojson'' )</tt>'''
<br>As above. If  ''geoJson''  is true, than the order within the list is longitude followed by latitiude. This corresponds to the format described in<br>http://geojson.org/geojson-spec.html#positions<br>
'''<tt>ensureGeoIndex( ''latitiude'' ,  ''longitude'' )</tt>'''
<br>Creates a geo-spatial index on all documents using  ''latitiude''  and  ''longitude''  as paths the latitiude and the longitude. The value of the attribute  ''latitiude''  and of the attribute  ''longitude''  must a double. All documents, which do not have the attribute paths or which values are not suitable, are ignored.<br>In case that the index was successfully created, the index indetifier is returned.<br>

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

 \n
\n
\n
=== The Near Operator ===
\n<br>
'''<tt>near( ''latitiude'' ,  ''longitude'' )</tt>'''
<br>This will find at most 100 documents near the coordinate ( ''latitiude'' ,  ''longitude'' ). The returned list is sorted according to the distance, with the nearest document coming first.<br>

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

<br>If you need the distance as well, then you can use<br>
'''<tt>near( ''latitiude'' ,  ''longitude'' ).distance()</tt>'''
<br>This will add an attribute <tt>_distance</tt> to all documents returned, which contains the distance of the given point and the document in meter.<br>

    avocado> db.geo.near(0,0).distance();
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "_distance" : 0 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "_distance" : 2476171.4106209576 }
    { "name" : "-10_-20", "loc" : [ -10, -20 ], "_id" : "144958:22284920", "_distance" : 2476171.4106209576 }
    ...more results...

<br>
'''<tt>near( ''latitiude'' ,  ''longitude'' ).distance( ''name'' )</tt>'''
<br>This will add an attribute <tt>name</tt> to all documents returned, which contains the distance of the given point and the document in meter.<br>

    avocado> db.geo.near(0,0).distance("my_distance");
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "my_distance" : 0 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "my_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "20_10", "loc" : [ 20, 10 ], "_id" : "144958:29756024", "my_distance" : 2476171.4106209576 }
    { "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "my_distance" : 2476171.4106209576 }
    ...more results...

<br>
'''<tt>near( ''latitiude'' ,  ''longitude'' ).limit( ''count'' )</tt>'''
<br>Limits the result to  ''count''  documents. Note that  ''count''  can be more than 100. To get less or more than 100 documents with distances, use<br>
'''<tt>near( ''latitiude'' ,  ''longitude'' ).distance().limit( ''count'' )</tt>'''
<br>This will return the first  ''count''  documents together with their distances in meters.<br>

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

<br>If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index. \n
\n
\n
=== The Within Operator ===
\n
\n
\n
=== The Geo Operator ===
\n<br>
'''<tt>geo( ''location'' )</tt>'''
<br>The next <tt>near</tt> operator will use the specific geo-spatial index.<br>
'''<tt>geo( ''location'' ,  ''geoJson'' )</tt>'''
<br>The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.<br>
'''<tt>geo( ''latitiude'' ,  ''longitude'' )</tt>'''
<br>The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.<br>Assume you have a location stored as list in the attribute <tt>home</tt> and a destination stored in the attribute <tt>work</tt>. Than you can use the <tt>geo</tt> operator to select, which coordinates to use in a near query.<br>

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

 \n
\n
\n
\n
== The Limit Operator ==
\nIf, for example, you display the result of a user search, then you are in general not interested in the completed result set, but only the first 10 documents. In this case, you can the "limit()" operator. This operators works like LIMIT in MySQL, it specifies a maximal number of documents to return.<br>

    > db.examples.limit(5);
    { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    { "age" : 6, "name" : "Name6", "first_name" : "Yes", "_id" : "9496015:11388789" }
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 25, "name" : "Name25", "first_name" : "Yes", "_id" : "9496015:12633973" }

<br>Specifying a limit of "0" returns no documents at all. If you do not need a limit, just do not add the limit operator. If you specifiy a negtive limit of -n, this will return the last n documents instead.<br>

    > db.examples.limit(5).limit(2);
    { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    
    > db.examples.limit(5).limit(-2);
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 25, "name" : "Name25", "first_name" : "Yes", "_id" : "9496015:12633973" }


\n
\n
== The Skip Operator ==
\n"skip" used together with "limit" can be used to implement pagination. The "skip" operator skips over the first n documents. So, in order to create result pages with 10 result documents per page, you can use "skip(n * 10).limit(10)" to access the n.th page.<br>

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


\n
\n
== The Count Operator ==
\nIf you are implementation pagination, then you need the total amount of documents a query returned. "count()" just does this. It returns the total amount of documents regardless of any "limit()" and "skip()" operator used before the "count()". If you really want these to be taken into account, use "count(true)".<br>

    > db.examples.skip(10).limit(2).count();
    33
    
    > db.examples.skip(10).limit(2).count(true);
    2


\n
\n
== The Explain Operator ==
\n<br>
'''<tt>explain()</tt>'''
<br>In order to optimise queries you need to know how the storage engine executed that type of query. You can use the <tt>explain</tt> operator to see how a query was executed.<br>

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

<br>The <tt>explain</tt> operator returns an object with the following attributes.<br>\n
*cursor: describes how the result set was computed.
*scannedIndexEntries: how many index entries were scanned
*scannedDocuments: how many documents were scanned
*matchedDocuments: the sum of all matched documents in each step
*runtime: the runtime in seconds \n\n 
\n    \n