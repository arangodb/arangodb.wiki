# HTTP Interface for Simple Queries

This is an introduction to ArangoDB's Http interface for simple queries.

<ul><li><a href="HttpSimple">HTTP Interface for Simple Queries</a> <ul><li><a href="HttpSimple#wiki-1HttpSimpleIntro">Simple Queries</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleHttp">Working with Simples Queries using HTTP</a> <ul><li><a href="HttpSimple#wiki-1HttpSimpleAll">POST /_api/simple/all</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleByExample">POST /_api/simple/by-example</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleFirstExample">POST /_api/simple/first-example</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleRange">POST /_api/simple/range</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleNear">POST /_api/simple/near</a> </li><li><a href="HttpSimple#wiki-1HttpSimpleWithin">POST /_api/simple/within</a> </li></ul>


  </li></ul>
</li></ul>


  

<a name="1HttpSimpleIntro"></a>

## Simple Queries

Simple queries can be used if the query condition is straight forward simple, i.e., a document reference, all documents, a query-by-example, or a simple geo query. In a simple query you can specify exactly one collection and one condition. The result can then be sorted and can be split into pages.

<a name="1HttpSimpleHttp"></a>

## Working with Simples Queries using HTTP

To limit the amount of results to be transferred in one batch, simple queries support a <tt>batchSize</tt> parameter that can optionally be used to tell the server to limit the number of results to be transferred in one batch to a certain value. If the query has more results than were transferred in one go, more results are waiting on the server so they can be fetched subsequently. If no value for the <tt>batchSize</tt> parameter is specified, the server will use a reasonable default value.

If the server has more documents than should be returned in a single batch, the server will set the <tt>hasMore</tt> attribute in the result. It will also return the id of the server-side cursor in the <tt>id</tt> attribute in the result. This id can be used with the cursor API to fetch any outstanding results from the server and dispose the server-side cursor afterwards.

<a name="1HttpSimpleAll"></a>
 XMLMISSING PUT /_api/simple/all XMLMISSING executes simple query "all" XMLMISSING 

 XMLMISSING PUT /_api/simple/all XMLMISSING 

Returns all documents of a collections. The call expects a JSON object as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>skip</tt>: The number of documents to skip in the query (optional).</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. The <tt>skip</tt> is applied before the <tt>limit</tt> restriction. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> for details.



Limit the amount of documents using <tt>limit</tt>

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


Using a <tt>batchSize</tt> value

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/all
    { "collection" : "4421689145", "batchSize" : 2 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "hasMore": true,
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
      "id":142116766,
      "count": 3000,
      "error": false
    }
 



<a name="1HttpSimpleByExample"></a>
 XMLMISSING PUT /_api/simple/by-example XMLMISSING executes simple query "by-example" XMLMISSING 

 XMLMISSING PUT /_api/simple/by-example XMLMISSING 

This will find all documents matching a given example.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>example</tt>: The example.</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> for details.



Matching an attribute:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/by-example
    { "collection" : "3179705695", "example" : [ { "i" : 1 } ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        { "a": { "k": 2, "j": 2 }, "i": 1, "_rev": 3181802847, "_id": "3179705695/3181802847" },
        { "a": { "j": 1 }, "i": 1, "_rev": 3181475167, "_id": "3179705695/3181475167" },
        { "a": { "k": 1, "j": 1 }, "i": 1, "_rev": 3181737311, "_id": "3179705695/3181737311" },
        { "i": 1, "_rev": 3181147487, "_id": "3179705695/3181147487" }
      ],
      "count": 4,
      "error": false,
      "hasMore": false,
      "code": 201
    }


Matching an attribute which is a sub-document:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/by-example
    { "collection" : "3179705695", "example" : [ { "a" : { "j" : 1 } } ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        { "a": { "j": 1 }, "i": 1, "_rev": 3181475167, "_id": "3179705695/3181475167" }
      ],
      "count": 1,
      "error": false,
      "hasMore": false,
      "code": 201
    }


Matching an attribute within a sub-document:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/by-example
    { "collection" : "3179705695", "example" : [ "a.j", 1 ] }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "result": [
        { "a": { "j": 1 }, "i": 1, "_rev": 3181475167, "_id": "3179705695/3181475167" },
        { "a": { "k": 1, "j": 1 }, "i": 1, "_rev": 3181737311, "_id": "3179705695/3181737311" }
      ],
      "count": 2,
      "error": false,
      "hasMore": false,
      "code": 201
    }
 



<a name="1HttpSimpleFirstExample"></a>
 XMLMISSING PUT /_api/simple/first-example XMLMISSING executes simple query "first-example" XMLMISSING 

 XMLMISSING PUT /_api/simple/first-example XMLMISSING 

This will return the first document matching a given example.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>example</tt>: The example.</li></ul>


Returns a result containing the document or <tt>HTTP 404</tt> if no document matched the example.



If a matching document was found:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/first-example
    { "collection" : "666351134", "example" : [ "a.j", 1, "a.k", 1 ] }
    
    HTTP/1.1 200 OK
    content-type: application/json
    
    {
      "error": false,
      "code": 200,
      "document": { "_rev": 668382750, "_id": "666351134/668382750", "a": { "k": 1, "j": 1, "l" : 10 }, "i": 1 }
    }


If no document was found:

    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/first-example
    { "collection" : "666351134", "example" : [ "a.j", 1, "a.k", 2 ] }
    
    HTTP/1.1 404 Not Found
    content-type: application/json
    
    {
      "errorMessage": "no match",
      "error": true,
      "code": 404,
      "errorNum": 404
    }
 



<a name="1HttpSimpleRange"></a>
 XMLMISSING PUT /_api/simple/range XMLMISSING executes simple range query XMLMISSING 

 XMLMISSING PUT /_api/simple/range XMLMISSING 

This will find all documents within a given range. You must declare a skip-list index on the attribute in order to be able to use a range query.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>attribute</tt>: The attribute path to check.</li></ul>


<ul><li><tt>left</tt>: The lower bound.</li></ul>


<ul><li><tt>right</tt>: The upper bound.</li></ul>


<ul><li><tt>closed</tt>: If true, use interval including <tt>left</tt> and <tt>right</tt>, otherwise exclude <tt>right</tt>, but include <tt>left</tt>.</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li></ul>


Returns a cursor containing the result, see <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a> for details.



    > curl --data @- -X PUT --dump - http://localhost:8529/_api/simple/range
    { "collection" : "6328369086", "attribute" : "i", "left" : 2, "right" : 4 }
    
    HTTP/1.1 201 Created
    content-type: application/json
    
    {
      "code": 201,
      "result": [
        { "_id": "6328369086/6329876414", "i": 2, "_rev": 6329876414 },
        { "_id": "6328369086/6329941950", "i": 3, "_rev": 6329941950 }
      ],
      "count": 2,
      "hasMore": false,
      "error": false
    }
 



<a name="1HttpSimpleNear"></a>
 XMLMISSING PUT /_api/simple/near XMLMISSING executes simple query "near" XMLMISSING 

 XMLMISSING PUT /_api/simple/near XMLMISSING 

The default will find at most 100 documents near a given coordinate. The returned list is sorted according to the distance, with the nearest document coming first. If there are near documents of equal distance, documents are chosen randomly from this set until the limit is reached.

In order to use the  XMLMISSING near XMLMISSING  operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> field to select a particular index.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>latitude</tt>: The latitude of the coordinate.</li></ul>


<ul><li><tt>longitude</tt>: The longitude of the coordinate.</li></ul>


<ul><li><tt>distance</tt>: If given, the attribute key used to store the distance. (optional)</li></ul>


<ul><li><tt>skip</tt>: The number of documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. The <tt>skip</tt> is applied before the <tt>limit</tt> restriction. The default is 100. (optional)</li></ul>


<ul><li><tt>geo</tt>: If given, the identifier of the geo-index to use. (optional)</li></ul>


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
 



<a name="1HttpSimpleWithin"></a>
 XMLMISSING PUT /_api/simple/within XMLMISSING executes simple query "within" XMLMISSING 

 XMLMISSING PUT /_api/simple/within XMLMISSING 

This will find all documents with in a given radius around the coordinate ( XMLMISSING latitude XMLMISSING ,  XMLMISSING longitude XMLMISSING ). The returned list is sorted by distance.

In order to use the  XMLMISSING within XMLMISSING  operator, a geo index must be defined for the collection. This index also defines which attribute holds the coordinates for the document. If you have more then one geo-spatial index, you can use the <tt>geo</tt> field to select a particular index.

The call expects a JSON hash array as body with the following attributes:

<ul><li><tt>collection</tt>: The identifier or name of the collection to query.</li></ul>


<ul><li><tt>latitude</tt>: The latitude of the coordinate.</li></ul>


<ul><li><tt>longitude</tt>: The longitude of the coordinate.</li></ul>


<ul><li><tt>radius</tt>: The maximal radius (in meters).</li></ul>


<ul><li><tt>distance</tt>: If given, the result attribute key used to store the distance values (optional). If specified, distances are returned in meters.</li></ul>


<ul><li><tt>skip</tt>: The documents to skip in the query. (optional)</li></ul>


<ul><li><tt>limit</tt>: The maximal amount of documents to return. (optional)</li></ul>


<ul><li><tt>geo</tt>: If given, the identifier of the geo-index to use. (optional)</li></ul>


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
 

 


