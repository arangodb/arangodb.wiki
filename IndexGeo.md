# Geo Indexes

This is an introduction to AvocadoDB's geo indexes.

<hr>

 <ol><li><a href="IndexGeo#wiki-1IndexGeoHttp">Accessing Geo Indexes via Http</a> <ol><li><a href="IndexGeo#wiki-1IndexGeoHttpEnsureGeo">POST /_api/index</a> </li><li><a href="IndexGeo#wiki-1IndexGeoHttpNear">POST /_api/simple/near</a> </li><li><a href="IndexGeo#wiki-1IndexGeoHttpWithin">POST /_api/simple/within</a> </li></ol>
</li><li><a href="IndexGeo#wiki-1IndexGeoShell">Accessing Geo Indexes from the Shell</a> <ol><li><a href="IndexGeo#wiki-1IndexGeoShellEnsureGeoIndex">collection.ensureGeoIndex</a> </li><li><a href="IndexGeo#wiki-1IndexGeoShellEnsureGeoConstraint">collection.ensureGeoConstraint</a> </li><li><a href="IndexGeo#wiki-1IndexGeoShellGeo">collection.geo</a> </li><li><a href="IndexGeo#wiki-1IndexGeoShellNear">collection.near</a> </li><li><a href="IndexGeo#wiki-1IndexGeoShellWithin">collection.within</a> </li></ol>
</li></ol>



 <hr>



AvocadoDB uses Hilbert curves to implement geo-spatial indexes. See this [blog](http://www.avocadodb.org/2012/03/31/using-hilbert-curves-and-polyhedrons-for-geo-indexing) for details.

A geo-spatial index assumes that the latitude is between -90 and 90 degree and the longitude is between -180 and 180 degree. A geo index will ignore all documents which do not fulfill these requirements.

A geo-spatial constraint makes the same assumptions, but documents not fulfilling these requirements are rejected.

<a name="1IndexGeoHttp"></a>

## Accessing Geo Indexes via Http

<a name="1IndexGeoHttpEnsureGeo"></a>
<b>POST /_api/index?collection=<em>collection-identifier</em></b>

Creates a geo-spatial index in the collection <em>collection-identifier</em>, if it does not already exist. Expects an object containing the index details.

<ul><li><tt>type</tt>: must be equal to <tt>"geo"</tt>.</li></ul>


<ul><li><tt>fields</tt>: A list with one or two attribute paths. 

 

 If it is a list with one attribute path <em>location</em>, then a geo-spatial index on all documents is created using <em>location</em> as path to the coordinates. The value of the attribute must be a list with at least two double values. The list must contain the latitude (first value) and the longitude (second value). All documents, which do not have the attribute path or with value that are not suitable, are ignored.

 

 If it is a list with two attribute paths <em>latitude</em> and <em>longitude</em>, then a geo-spatial index on all documents is created using <em>latitude</em> and <em>longitude</em> as paths the latitude and the longitude. The value of the attribute <em>latitude</em> and of the attribute <em>longitude</em> must a double. All documents, which do not have the attribute paths or which values are not suitable, are ignored.</li></ul>


<ul><li><tt>geoJson</tt>: If a geo-spatial index on a <em>location</em> is constructed and <tt>geoJson</tt> is <tt>true</tt>, then the order within the list is longitude followed by latitude. This corresponds to the format described in 

 

 [http://geojson.org/geojson-spec.html#positions](http://geojson.org/geojson-spec.html#positions)</li></ul>


<ul><li><tt>constraint</tt>: If <tt>constraint</tt> is <tt>true</tt>, then a geo-spatial constraint instead of an index is created.</li></ul>


<ul><li><tt>ignoreNull</tt>: If a geo-spatial constraint is created and <em>ignoreNull</em> is true, then documents with a null in <em>location</em> or at least one null in <em>latitude</em> or <em>longitude</em> are ignored.</li></ul>


If the index does not already exists and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <em>collection-identifier</em> is unknown, then a <tt>HTTP 404</tt> is returned. It is possible to specify a name instead of an identifier.

<b>Examples</b>



Creating a geo index with a location attribute:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/95560976
    { "type" : "geo", "fields" : [ "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "geoJson": false,
      "fields": [
        "b"
      ],
      "id": "161370297/162222265",
      "type": "geo1",
      "constraint" : false,
      "isNewlyCreated": true,
      "error": false
    }


Creating a geo index with latitude and longitude attributes:

    > curl --data @- -X POST --dump - http://localhost:8529/_api/index/99886352
    { "type" : "geo", "fields" : [ "e", "f" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "e",
        "f"
      ],
      "id": "164647097/165564601",
      "type": "geo2",
      "constraint" : false,
      "isNewlyCreated": true,
      "error": false
    }
 


 <hr>



<a name="1IndexGeoHttpNear"></a>
<b>PUT /_api/simple/near</b>

The default will find at most 100 documents near a given coordinate. The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> field to select a particular index.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>latitude</tt>: The latitude of the coordinate.</li></ul>


<ul><li><tt>longitude</tt>: The longitude of the coordinate.</li></ul>


<ul><li><tt>distance</tt>: If given, the attribute key used to store the distance. (optional)</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. The <tt>skip</tt> is applied before the <tt>limit</tt> restriction. The default is 100. (optional)</li></ul>


<ul><li><tt>geo</tt>: If given, the identifier of the geo-index to use. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for Cursors</a> for details.

<b>Examples</b>



Without distance:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/near
    { "collection" : "11172897562", "latitude" : 0, "longitude" : 0, "skip" : 1, "limit" : 2 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "hasMore": false,
      "count": 5,
      "result": [
        {
          "_id": "11172897562/11178271514",
          "loc": [
            0,
            -10
          ],
          "_rev": 11178271514
        },
        {
          "_id": "11172897562/11177616154",
          "loc": [
            -10,
            0
          ],
          "_rev": 11177616154
        }
      ],
      "code": 201,
      "error": false
    }


With distance:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/near
    { "collection" : "11182465818", "latitude" : 0, "longitude" : 0, "limit" : 2, "distance" : "distance" }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "hasMore": false,
      "count": 5,
      "result": [
        {
          "distance": 0,
          "_id": "11182465818/11187905306",
          "loc": [
            0,
            0
          ],
          "_rev": 11187905306
        },
        {
          "distance": 1111949.26644559,
          "_id": "11182465818/11187839770",
          "loc": [
            0,
            -10
          ],
          "_rev": 11187839770
        }
      ],
      "code": 201,
      "error": false
    }
 


 <hr>



<a name="1IndexGeoHttpWithin"></a>
<b>PUT /_api/simple/within</b>

This will find all documents with in a given radius around the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> field to select a particular index.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>latitude</tt>: The latitude of the coordinate.</li></ul>


<ul><li><tt>longitude</tt>: The longitude of the coordinate.</li></ul>


<ul><li><tt>radius</tt>: The maximal radius.</li></ul>


<ul><li><tt>distance</tt>: If given, the attribute key used to store the distance. (optional)</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li></ul>


<ul><li><tt>geo</tt>: If given, the identifier of the geo-index to use. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for Cursors</a> for details.

<b>Examples</b>



Without distance:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/within
    { "collection" : "2076584128", "latitude" : 0, "longitude" : 0, "skip" : 1, "radius" : 1111950 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        {
          "_id": "2076584128/2082744512",
          "loc": [ 10, 0 ],
          "_rev": 2082744512
        },
        {
          "_id": "2076584128/2082089152",
          "loc": [ 0, 10 ],
          "_rev": 2082089152
        },
        {
          "_id": "2076584128/2081302720",
          "loc": [ -10, 0 ],
          "_rev": 2081302720
        },
        {
          "_id": "2076584128/2081958080",
          "loc": [ 0, -10 ],
          "_rev": 2081958080
        }
      ],
      "code": 201,
      "hasMore": false,
      "count": 4,
      "error": false
    }


With distance:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/within
    { "collection" : "2086152384", "latitude" : 0, "longitude" : 0, "distance" : "distance", "radius" : 1111950 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        {
          "distance": 0,
          "_id": "2086152384/2091591872",
          "loc": [ 0, 0 ],
          "_rev": 2091591872
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2090870976",
          "loc": [ -10, 0 ],
          "_rev": 2090870976
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2091657408",
          "loc": [ 0, 10 ],
          "_rev": 2091657408
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2092312768",
          "loc": [ 10, 0 ],
          "_rev": 2092312768
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2091526336",
          "loc": [ 0, -10 ],
          "_rev": 2091526336
        }
      ],
      "code": 201,
      "hasMore": false,
      "count": 5,
      "error": false
    }
 


 <hr>



<a name="1IndexGeoShell"></a>

## Accessing Geo Indexes from the Shell

<a name="1IndexGeoShellEnsureGeoIndex"></a>
<b><em>collection</em>.ensureGeoIndex(<em>location</em>)</b>

Creates a geo-spatial index on all documents using <em>location</em> as path to the coordinates. The value of the attribute must be a list with at least two double values. The list must contain the latitude (first value) and the longitude (second value). All documents, which do not have the attribute path or with value that are not suitable, are ignored.

In case that the index was successfully created, the index identifier is returned.

<b><em>collection</em>.ensureGeoIndex(<em>location</em>, <tt>true</tt>)</b>

As above which the exception, that the order within the list is longitude followed by latitude. This corresponds to the format described in

[http://geojson.org/geojson-spec.html#positions](http://geojson.org/geojson-spec.html#positions)

<b><em>collection</em>.ensureGeoIndex(<em>latitude</em>, <em>longitude</em>)</b>

Creates a geo-spatial index on all documents using <em>latitude</em> and <em>longitude</em> as paths the latitude and the longitude. The value of the attribute <em>latitude</em> and of the attribute <em>longitude</em> must a double. All documents, which do not have the attribute paths or which values are not suitable, are ignored.

In case that the index was successfully created, the index identifier is returned.

<b>Examples</b>



Create an geo index for a list attribute:

    avocado> db.geo.ensureGeoIndex("loc");
    { "id" : "127629/47772301", "type" : "geo1", "geoJson" : false, "fields" : ["loc"], "isNewlyCreated" : true }
    
    avocado> for (i = -90;  i <= 90;  i += 10) {
    .......>   for (j = -180; j <= 180; j += 10) {
    .......>     db.geo.save({ name : "Name/" + i + "/" + j,
    .......>                   loc: [ i, j ] });
    .......>   }
    .......> }
    
    avocado> db.geo.count();
    703
    
    avocado> db.geo.near(0,0).limit(3).toArray();
    [ { "_id" : "154092:24861164", "_rev" : 24861164, "name" : "Name/0/0", "loc" : [0, 0]},
      { "_id" : "154092:24926700", "_rev" : 24926700, "name" : "Name/0/10", "loc" : [0, 10]},
      { "_id" : "154092:22436332", "_rev" : 22436332, "name" : "Name/-10/0", "loc" : [-10, 0]}]
    
    avocado> db.geo.near(0,0).count();
    100


Create an geo index for a hash array attribute:

    avocado> db.geo2.ensureGeoIndex("location.latitude", "location.longitude");
    { "id" : "87612/1070652", "type" : "geo2", "fields" : ["location.latitude", "location.longitude"], "isNewlyCreated" : true }
    
    avocado> for (i = -90;  i <= 90;  i += 10) {
    .......>   for (j = -180; j <= 180; j += 10) {
    .......>     db.geo2.save({ name : "Name/" + i + "/" + j,
    .......>                    location: { latitude : i,
    .......>                                longitude : j } });
    .......>   }
    .......> }
    
    avocado> db.geo2.near(0,0).limit(3).toArray();
    [{
       "_id" : "48126444:72964588",
       "_rev" : 72964588, 
       "location" : { "latitude" : 0, "longitude" : 0}, 
       "name" : "Name/0/0"
     },
     {
       "_id" : "48126444:73030124",
       "_rev" : 73030124, 
       "location" : { "latitude" : 0, "longitude" : 10}, 
       "name" : "Name/0/10"
     },
     {
       "_id" : "48126444:70539756",
       "_rev" : 70539756,
       "location" : { "latitude" : -10, "longitude" : 0},
       "name" : "Name/-10/0"
     }]
 


 <hr>



<a name="1IndexGeoShellEnsureGeoConstraint"></a>
<b><em>collection</em>.ensureGeoConstraint(<em>location</em>, <em>ignore-null</em>)</b>

<b><em>collection</em>.ensureGeoConstraint(<em>location</em>, <tt>true</tt>, <em>ignore-null</em>)</b>

<b><em>collection</em>.ensureGeoConstraint(<em>latitude</em>, <em>longitude</em>, <em>ignore-null</em>)</b>

Works like <tt>ensureGeoIndex</tt> but requires that the documents contain a valid geo definition. If <em>ignore-null</em> is true, then documents with a null in <em>location</em> or at least one null in <em>latitude</em> or <em>longitude</em> are ignored. 


 <hr>



<a name="1IndexGeoShellGeo"></a>
<b><em>collection</em>.geo(<em>location</em>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b><em>collection</em>.geo(<em>location</em>, <tt>true</tt>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b><em>collection</em>.geo(<em>latitude</em>, <em>longitude</em>)</b>

The next <tt>near</tt> or <tt>within</tt> operator will use the specific geo-spatial index.

<b>Examples</b>



Assume you have a location stored as list in the attribute <tt>home</tt> and a destination stored in the attribute <tt>work</tt>. Than you can use the <tt>geo</tt> operator to select, which coordinates to use in a near query.

    avocado> for (i = -90;  i <= 90;  i += 10) {
    .......>   for (j = -180;  j <= 180;  j += 10) {
    .......>     db.complex.save({ name : "Name/" + i + "/" + j, 
    .......>                       home : [ i, j ], 
    .......>                       work : [ -i, -j ] });
    .......>   }
    .......> }
    
    avocado> db.complex.near(0, 170).limit(5);
    exception in file \'/simple-query\' at 1018,5: an geo-index must be known
    
    avocado> db.complex.ensureGeoIndex("home");
    avocado> db.complex.near(0, 170).limit(5).toArray();
    [ { _id : 48834092:74655276, _rev : 74655276, name : Name/0/170, home : [ 0, 170 ], work : [ 0, -170 ] },
      { _id : 48834092:74720812, _rev : 74720812, name : Name/0/180, home : [ 0, 180 ], work : [ 0, -180 ] }, 
      { _id : 48834092:77080108, _rev : 77080108, name : Name/10/170, home : [ 10, 170 ], work : [ -10, -170 ] },
      { _id : 48834092:72230444, _rev : 72230444, name : Name/-10/170, home : [ -10, 170 ], work : [ 10, -170 ] },
      { _id : 48834092:72361516, _rev : 72361516, name : Name/0/-180, home : [ 0, -180 ], work : [ 0, 180 ] } ]      
    
    avocado> db.complex.geo("work").near(0, 170).limit(5);
    exception in file \'/simple-query\' at 1018,5: an geo-index must be known
    
    avocado> db.complex.ensureGeoIndex("work");
    avocado> db.complex.geo("work").near(0, 170).limit(5).toArray();
    [ { _id : 48834092:72427052, _rev : 72427052, name : Name/0/-170, home : [ 0, -170 ], work : [ 0, 170 ] }, 
      { _id : 48834092:72361516, _rev : 72361516, name : Name/0/-180, home : [ 0, -180 ], work : [ 0, 180 ] }, 
      { _id : 48834092:70002220, _rev : 70002220, name : Name/-10/-170, home : [ -10, -170 ], work : [ 10, 170 ] }, 
      { _id : 48834092:74851884, _rev : 74851884, name : Name/10/-170, home : [ 10, -170 ], work : [ -10, 170 ] }, 
      { _id : 48834092:74720812, _rev : 74720812, name : Name/0/180, home : [ 0, 180 ], work : [ 0, -180 ] } ]
 


 <hr>



<a name="1IndexGeoShellNear"></a>
<b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>)</b>

The default will find at most 100 documents near the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached. It is possible to change the limit using the <em>limit</em> operator.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).limit(<em>limit</em>)</b>

Limits the result to <em>limit</em> documents. Note that <em>limit</em> can be more than 100, this will raise the default limit.

<b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).distance()</b>

This will add an attribute <tt>distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<b><em>collection</em>.near(<em>latitude</em>, <em>longitude</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

<b>Examples</b>



To get the nearst two locations:

    avocado> db.geo.near(0,0).limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:22348544, _rev : 22348544, name : Name/-10/0, loc : [ -10, 0 ] } ]


If you need the distance as well, then you can use:

    avocado> db.geo.near(0,0).distance().limit(2).toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] } ]
 


 <hr>



<a name="1IndexGeoShellWithin"></a>
<b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>)</b>

This will find all documents with in a given radius around the coordinate (<em>latitude</em>, <em>longitude</em>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> operator to select a particular index.

<b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>).distance()</b>

This will add an attribute <tt>_distance</tt> to all documents returned, which contains the distance between the given point and the document in meter.

<b><em>collection</em>.within(<em>latitude</em>, <em>longitude</em>, <em>radius</em>).distance(<em>name</em>)</b>

This will add an attribute <em>name</em> to all documents returned, which contains the distance between the given point and the document in meter.

<b>Examples</b>



To find all documents within a radius of 2000 km use:

    avocado> db.geo.within(0, 0, 2000 * 1000).distance().toArray();
    [ { _id : 131840:24773376, _rev : 24773376, distance : 0, name : Name/0/0, loc : [ 0, 0 ] }, 
      { _id : 131840:24707840, _rev : 24707840, distance : 1111949.3, name : Name/0/-10, loc : [ 0, -10 ] },
      { _id : 131840:24838912, _rev : 24838912, distance : 1111949.3, name : Name/0/10, loc : [ 0, 10 ] },
      { _id : 131840:22348544, _rev : 22348544, distance : 1111949.3, name : Name/-10/0, loc : [ -10, 0 ] },
      { _id : 131840:27198208, _rev : 27198208, distance : 1111949.3, name : Name/10/0, loc : [ 10, 0 ] },
      { _id : 131840:22414080, _rev : 22414080, distance : 1568520.6, name : Name/-10/10, loc : [ -10, 10 ] },
      { _id : 131840:27263744, _rev : 27263744, distance : 1568520.6, name : Name/10/10, loc : [ 10, 10 ] },
      { _id : 131840:22283008, _rev : 22283008, distance : 1568520.6, name : Name/-10/-10, loc : [ -10, -10 ] },
      { _id : 131840:27132672, _rev : 27132672, distance : 1568520.6, name : Name/10/-10, loc : [ 10, -10 ] } ]
 


 


