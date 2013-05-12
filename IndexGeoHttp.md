# Accessing Geo Indexes via Http

 <a href="IndexSkiplistHttp">prev</a> | <a href="ImplementorManual">home</a> | <a href="IndexFulltextHttp">next</a> 


<ul><li><a href="IndexGeoHttp">Accessing Geo Indexes via Http</a>
<ul><li><a href="IndexGeoHttp#wiki-1IndexGeoHttpEnsureGeo">POST /_api/index</a></li>
<li><a href="IndexGeoHttp#wiki-1IndexGeoHttpNear">PUT /_api/simple/near</a></li>
<li><a href="IndexGeoHttp#wiki-1IndexGeoHttpWithin">PUT /_api/simple/within</a> </li>
</ul>
</li>
</ul>


 <a name="1IndexGeoHttpEnsureGeo"></a>


 <tt>POST /_api/index</tt> - creates a geo-spatial index

 <tt>POST /_api/index?collection=<tt>collection-name</tt></tt>

Creates a geo-spatial index in the collection <tt>collection-name</tt>, if it does not already exist. Expects an object containing the index details.


<ul><li><tt>type</tt>: must be equal to <tt>"geo"</tt>.</li>
</ul>



<ul><li><tt>fields</tt>: A list with one or two attribute paths.If it is a list with one attribute path <tt>location</tt>, then a geo-spatial index on all documents is created using <tt>location</tt> as path to the coordinates. The value of the attribute must be a list with at least two double values. The list must contain the latitude (first value) and the longitude (second value). All documents, which do not have the attribute path or with value that are not suitable, are ignored.If it is a list with two attribute paths <tt>latitude</tt> and <tt>longitude</tt>, then a geo-spatial index on all documents is created using <tt>latitude</tt> and <tt>longitude</tt> as paths the latitude and the longitude. The value of the attribute <tt>latitude</tt> and of the attribute <tt>longitude</tt> must a double. All documents, which do not have the attribute paths or which values are not suitable, are ignored.</li>
</ul>



<ul><li><tt>geoJson</tt>: If a geo-spatial index on a <tt>location</tt> is constructed and <tt>geoJson</tt> is <tt>true</tt>, then the order within the list is longitude followed by latitude. This corresponds to the format described in <a href="http://geojson.org/geojson-spec.html#positions">http://geojson.org/geojson-spec.html#positions</a></li>
</ul>



<ul><li><tt>constraint</tt>: If <tt>constraint</tt> is <tt>true</tt>, then a geo-spatial constraint is created. The constraint is a non-unique variant of the index. Note that it is also possible to set the <tt>unique</tt> attribute instead of the <tt>constraint</tt> attribute.</li>
</ul>



<ul><li><tt>ignoreNull</tt>: If a geo-spatial constraint is created and <tt>ignoreNull</tt> is true, then documents with a null in <tt>location</tt> or at least one null in <tt>latitude</tt> or <tt>longitude</tt> are ignored.</li>
</ul>


If the index does not already exist and could be created, then a <tt>HTTP 201</tt> is returned. If the index already exists, then a <tt>HTTP 200</tt> is returned.

If the <tt>collection-name</tt> is unknown, then a <tt>HTTP 404</tt> is returned.



Creating a geo index with a location attribute:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=demo
    { "type" : "geo", "fields" : [ "b" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "geoJson": false,
      "fields": [
        "b"
      ],
      "id": "demo/162222265",
      "type": "geo1",
      "unique" : false,
      "constraint" : false,
      "isNewlyCreated": true,
      "error": false
    }


Creating a geo index with latitude and longitude attributes:



    > curl --data @- -X POST --dump - http://localhost:8529/_api/index?collection=demo
    { "type" : "geo", "fields" : [ "e", "f" ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "fields": [
        "e",
        "f"
      ],
      "id": "demo/165564601",
      "type": "geo2",
      "unique" : false,
      "constraint" : false,
      "isNewlyCreated": true,
      "error": false
    }
 

<a name="1IndexGeoHttpNear"></a>


 <tt>PUT /_api/simple/near</tt> - executes simple query "near"

 <tt>PUT /_api/simple/near</tt>

The default will find at most 100 documents near a given coordinate. The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached.

In order to use the <tt>near</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> field to select a particular index.

The call expects a JSON hash array as body with the following attributes:


<ul><li><tt>collection</tt>: The name of the collection to query.</li>
</ul>



<ul><li><tt>latitude</tt>: The latitude of the coordinate.</li>
</ul>



<ul><li><tt>longitude</tt>: The longitude of the coordinate.</li>
</ul>



<ul><li><tt>distance</tt>: If given, the attribute key used to store the distance. (optional)</li>
</ul>



<ul><li><tt>skip</tt>: The number of documents to skip in the query. (optional)</li>
</ul>



<ul><li><tt>limit</tt>: The maximal amount of documents to return. The <tt>skip</tt> is applied before the <tt>limit</tt> restriction. The default is 100. (optional)</li>
</ul>



<ul><li><tt>geo</tt>: If given, the identifier of the geo-index to use. (optional)</li>
</ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> for details.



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
          "loc": [ 0, -10 ],
          "_rev": "11178271514"
        },
        {
          "_id": "11172897562/11177616154",
          "loc": [ -10, 0 ],
          "_rev": "11177616154"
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
          "loc": [ 0, 0 ],
          "_rev": "11187905306"
        },
        {
          "distance": 1111949.26644559,
          "_id": "11182465818/11187839770",
          "loc": [ 0, -10 ],
          "_rev": "11187839770"
        }
      ],
      "code": 201,
      "error": false
    }
 

<a name="1IndexGeoHttpWithin"></a>


 <tt>PUT /_api/simple/within</tt> - executes simple query "within"

 <tt>PUT /_api/simple/within</tt>

This will find all documents with in a given radius around the coordinate (<tt>latitude</tt>, <tt>longitude</tt>). The returned list is sorted by distance.

In order to use the <tt>within</tt> operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> field to select a particular index.

The call expects a JSON hash array as body with the following attributes:


<ul><li><tt>collection</tt>: The name of the collection to query.</li>
</ul>



<ul><li><tt>latitude</tt>: The latitude of the coordinate.</li>
</ul>



<ul><li><tt>longitude</tt>: The longitude of the coordinate.</li>
</ul>



<ul><li><tt>radius</tt>: The maximal radius (in meters).</li>
</ul>



<ul><li><tt>distance</tt>: If given, the result attribute key used to store the distance values (optional). If specified, distances are returned in meters.</li>
</ul>



<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li>
</ul>



<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li>
</ul>



<ul><li><tt>geo</tt>: If given, the identifier of the geo-index to use. (optional)</li>
</ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> for details.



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
          "_rev": "2082744512"
        },
        {
          "_id": "2076584128/2082089152",
          "loc": [ 0, 10 ],
          "_rev": "2082089152"
        },
        {
          "_id": "2076584128/2081302720",
          "loc": [ -10, 0 ],
          "_rev": "2081302720"
        },
        {
          "_id": "2076584128/2081958080",
          "loc": [ 0, -10 ],
          "_rev": "2081958080"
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
          "_rev": "2091591872"
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2090870976",
          "loc": [ -10, 0 ],
          "_rev": "2090870976"
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2091657408",
          "loc": [ 0, 10 ],
          "_rev": "2091657408"
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2092312768",
          "loc": [ 10, 0 ],
          "_rev": "2092312768"
        },
        {
          "distance": 1111949.26644559,
          "_id": "2086152384/2091526336",
          "loc": [ 0, -10 ],
          "_rev": "2091526336"
        }
      ],
      "code": 201,
      "hasMore": false,
      "count": 5,
      "error": false
    }
 


