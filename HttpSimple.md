# HTTP Interface for Simple Queries

This is an introduction to AvocadoDB's Http interface for simple queries.

<hr>

 <ol><li><a href="HttpSimple#wiki-1HttpSimpleIntro">Simple Queries</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleHttp">Working with Simples Queries using HTTP</a> <ol><li><a href="HttpSimple#wiki-1HttpSimpleAll">POST /_api/simple/all</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleNear">POST /_api/simple/near</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleWithin">POST /_api/simple/within</a> </li></ol>



  </li></ol>



 <hr>



<a name="1HttpSimpleIntro"></a>

## Simple Queries

Simple queries can be used if the query condition is straight forward simple, i. e., a document reference, all documents, a query-by-example, or a simple geo query. In a simple query you can specify exactly one collection and one condition. The result can then be sorted and result can be split into pages.

<a name="1HttpSimpleHttp"></a>

## Working with Simples Queries using HTTP

<a name="1HttpSimpleAll"></a>
<b>PUT /_api/simple/all</b>

Returns all documents of a collections. The call expects an JSON object as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. The <tt>skip</tt> is applied before the <tt>limit</tt> restriction. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for Cursors</a> for details.

<b>Examples</b>



Limit the amount of documents using

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/all
    { "collection" : "4421689145", "skip" : 2900, "limit" : 2 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "hasMore": false,
      "result": [
        {
          "n": 1679,
          "_rev": 4533165881,
          "_id": "4421689145/4533165881"
        },
        {
          "n": 679,
          "_rev": 4467629881,
          "_id": "4421689145/4467629881"
        }
      ],
      "count": 2,
      "error": false
    }
 


 <hr>



<a name="1HttpSimpleNear"></a>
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
          "loc": [ 0, -10 ],
          "_rev": 11178271514
        },
        {
          "_id": "11172897562/11177616154",
          "loc": [ -10, 0 ],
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
          "loc": [ 0, 0 ],
          "_rev": 11187905306
        },
        {
          "distance": 1111949.26644559,
          "_id": "11182465818/11187839770",
          "loc": [ 0, -10 ],
          "_rev": 11187839770
        }
      ],
      "code": 201,
      "error": false
    }
 


 <hr>



<a name="1HttpSimpleWithin"></a>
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

 


