# Lightweight HTTP Interface 

    
The AvocadoDB has a REST interface for accessing the resources. It provides a lightweight HTTP interface to execute actions.




## Actions 

Actions are small JavaScript functions which are used to compute the result of a request. Normally, the function will use the request parameter  ''collection''  to locate a collection, compute the result and return this result as JSON object.

An action is defined using the function `defineAction`. You need to provide a path, a function, and a description of the parameters.




This will define a new action accessible under `/_action/pagination`, with three parameters  ''collection'' ,  ''blocksize'' , and  ''page'' . The action function is called with two parameters  ''req''  and  ''res'' . The variable  ''req''  contains the request parameters. The result is stored in the variable  ''res'' .

The function `queryResult` is predefined. It expects three parameters, the request, the response, and a result set. The function `queryResult` uses the parameters  ''blocksize''  and  ''page''  to paginate the result.




The result contains the  ''total''  number of documents, the number of documents returned in  ''count'' , the  ''offset'' , the  ''blocksize'' , the current  ''page'' , and the  ''documents'' .

There is an alternative function `queryReferences`, which will only return the document references, not the whole document.




You can then use the rest interface to extract the documents.







### Query Building Functions 

The following functions can be used to build the result-set.


'''`all()`'''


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

 


 
'''`distance()`'''


Aguments the result-set of a `near` or `within` query with the distance of the document to the given point. The distance is returned in an attribute `_distance`. This is the distance in meters.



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




'''`distance( ''name'' )`'''


Same as above, with the exception, that the distance is returned in an attribute called  ''name'' .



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

 


 
'''`document( ''document-identifier'' )`'''


The `document` operator finds a document given it's identifier. It returns the empty result set or a result set containing the document with document identifier  ''document-identifier'' .



    avocado> var x = db.examples.all().next();
    
    avocado> db.examples.document(x._id);
    { "age" : 4, "name" : "Name4", "_id" : "148759:2114839" }

 


 
'''`geo( ''location'' )`'''


The next `near` operator will use the specific geo-spatial index.


'''`geo( ''location'' ,  ''geoJson'' )`'''


The next `near` or `within` operator will use the specific geo-spatial index.


'''`geo( ''latitiude'' ,  ''longitude'' )`'''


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

 


 
'''`limit( ''number'' )`'''


Limits a result to the first  ''number''  documents. If  ''number''  is negative, the result set is limited to the last  ''-number''  documents.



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

 


 
'''`near( ''latitiude'' ,  ''longitude'' )`'''


This will find at most 100 documents near the coordinate ( ''latitiude'' ,  ''longitude'' ). The returned list is sorted according to the distance, with the nearest document coming first.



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


'''`near( ''latitiude'' ,  ''longitude'' ).distance()`'''


This will add an attribute `_distance` to all documents returned, which contains the distance of the given point and the document in meter.



    avocado> db.geo.near(0,0).distance();
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "_distance" : 0 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "_distance" : 2476171.4106209576 }
    { "name" : "-10_-20", "loc" : [ -10, -20 ], "_id" : "144958:22284920", "_distance" : 2476171.4106209576 }
    ...more results...




'''`near( ''latitiude'' ,  ''longitude'' ).distance( ''name'' )`'''


This will add an attribute `name` to all documents returned, which contains the distance of the given point and the document in meter.



    avocado> db.geo.near(0,0).distance("my_distance");
    { "name" : "0_0", "loc" : [ 0, 0 ], "_id" : "144958:24840824", "my_distance" : 0 }
    { "name" : "0_10", "loc" : [ 0, 10 ], "_id" : "144958:24906360", "my_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "20_10", "loc" : [ 20, 10 ], "_id" : "144958:29756024", "my_distance" : 2476171.4106209576 }
    { "name" : "-20_-10", "loc" : [ -20, -10 ], "_id" : "144958:19925624", "my_distance" : 2476171.4106209576 }
    ...more results...




'''`near( ''latitiude'' ,  ''longitude'' ).limit( ''count'' )`'''


Limits the result to  ''count''  documents. Note that  ''count''  can be more than 100. To get less or more than 100 documents with distances, use


'''`near( ''latitiude'' ,  ''longitude'' ).distance().limit( ''count'' )`'''


This will return the first  ''count''  documents together with their distances in meters.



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


 
'''`select()`'''


The "select" operator finds all documents which match a given example.

MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING MISSIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIING 


 
'''`skip( ''number'' )`'''


Skips the first  ''number''  documents.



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

 


 
'''`within( ''latitiude'' ,  ''longitude'' ,  ''radius'' )`'''


This will find all documents with in a given radius around the coordinate ( ''latitiude'' ,  ''longitude'' ). The returned list is unsorted.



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


'''`within( ''latitiude'' ,  ''longitude'' ,  ''radius'' ).distance()`'''


This will add an attribute `_distance` to all documents returned, which contains the distance of the given point and the document in meter.



    avocado> db.geo.within(0,0,5 * 1000 * 1000).distance();
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900", "_distance" : 0 }
    { "name" : "Name10-0", "loc" : [ 10, 0 ], "_id" : "162972:27032732", "_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772", "_distance" : 2476171.4106209576 }
    { "name" : "Name20--10", "loc" : [ 20, -10 ], "_id" : "162972:29392028", "_distance" : 2476171.4106209576 }
    ...more results...




'''`within( ''latitiude'' ,  ''longitude'' ,  ''radius'' ).distance( ''name'' )`'''


This will add an attribute  ''name''  to all documents returned, which contains the distance of the given point and the document in meter.



    avocado> db.geo.within(0,0,5 * 1000 * 1000).distance("my_distance");
    { "name" : "Name0-0", "loc" : [ 0, 0 ], "_id" : "162972:24607900", "my_distance" : 0 }
    { "name" : "Name10-0", "loc" : [ 10, 0 ], "_id" : "162972:27032732", "my_distance" : 1111949.2664455874 }
    .
    .
    { "name" : "Name-20-10", "loc" : [ -20, 10 ], "_id" : "162972:19823772", "my_distance" : 2476171.4106209576 }
    { "name" : "Name20--10", "loc" : [ 20, -10 ], "_id" : "162972:29392028", "my_distance" : 2476171.4106209576 }
    ...more results...



If you have more then one geo-spatial index, you can use the `geo` operator to select a particular index. 











## REST Interface 

Each resource has an identifier, which allows to access the given resource.


* collection: A collection can be referenced using the collection identifier or the collection name.


* document: A document can be referenced using the collection identifier and the document identifier. Alternativly you can use a document reference which is a string of the form "collection-identifier:document-identifier".


* index: An index can be referenced using the index identifier.


* revision: Each document has a unique document identifier. However, it is possible to update documents. In this case the document identifier stays the same. Each new revision of such a document gets a new revision number.


* etag: A revision of a document has an etag.








### CRUD for Documents 

The basic operations (create, read, update, delete) for documents are mapped to the standard HTTP methods (POST, GET, PUT, DELETE). An identifier for the revision is returned in the "ETag" field. If you modify a document, you can use the "ETag" field to detect conflicts.


'''`POST /_document/ ''collection-identifier'' `'''


Creates a new document in the collection identified by the  ''collection-identifier'' . A JSON representation of the document must be passed in the body of the POST request. If the document was created, then a HTTP 201 is returned and the "Location" header contains the path to the newly created document. The "ETag" contains the revision of the newly created document.



    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/9496015
    { "Hallo" : "World" }
    
    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13323664"
    location: /_document/9496015:13323664
    content-length: 0



If the  ''collection-identifier''  is unknown, then a HTTP 404 is returned.



    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/9496016
    { "Hallo" : "World" }
    
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 90
    
    { "error" : true, "message" : "collection /_collection/9496016 not found", "code" : 404}



If the body does not contain a valid JSON representation of an document, then a HTTP 400 is returned.



    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/9496015
    { Hallo }
    
    HTTP/1.1 400 Bad Request
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 71
    
    { "error" : true, "message" : "expecting attribute name", "code" : 400}




'''`POST /_document/ ''collection-name'' `'''


Creates a new document in the collection named  ''collection-name'' .



    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/examples
    { "Hallo" : "World" }
    
    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13389200"
    location: /_document/9496015:13389200
    content-length: 0

 





'''`GET /_document/ ''document-reference'' `'''


Returns the document referenced by  ''document-reference'' . If the document exists, then a HTTP 200 is returned and the JSON representation of the document is the body of the response.



    > curl --data \'@\'- -X POST --dump - http://localhost:8529/_document/examples
    { "Hallo" : "World" }
    
    HTTP/1.1 201 Created
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658604"
    location: /_document/9496015:13658604
    content-length: 0
    
    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13658604"
    content-length: 43
    
    {"Hallo":"World","_id":"9496015:13658604"}



If the document-reference points to a non-existing document, then a HTTP 404 is returned and the body contains an error document.



    > curl --dump - http://localhost:8529/_document/145168:2176785
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 94
    
    { "error" : true, "message" : "document /_document/145168:2176785 not found", "code" : 404}

 





'''`PUT /_document/ ''document-reference'' `'''


Updates the document referenced by  ''document-reference'' . If the document exists and could be updated, then a HTTP 201 is returned and the "ETag" header contains the new revision of the document.



    > curl --data @- -X PUT --dump - http://localhost:8529/_document/9496015:13658604
    { "Hallo" : "You" }
    
    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 0
    
    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 41
    
    {"Hallo":"You","_id":"9496015:13658604"}



If the document does not exists, then a HTTP 404 is returned.



    > curl --data @- -X PUT --dump - http://localhost:8529/_document/9496015:13658605
    {}
    
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 95
    
    { "error" : true, "message" : "document /_document/9496015:13658605 not found", "code" : 404}



If an etag is supplied in the "ETag" field, then the AvocadoDB checks that the revision of the document is equal to the etag. If there is a mismatch, then a HTTP 409 conflict is returned and no update is performed.



    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "13865832"
    content-length: 41
    
    {"Hallo":"You","_id":"9496015:13658604"}
    
    >curl --data @- -X PUT --header \'etag: "13865832"\' --dump - http://localhost:8529/_document/9496015:13658604
    { "Hallo" : "World" }
    
    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14252313"
    content-length: 0
    
    > curl --data @- -X PUT --header \'etag: "13865832"\' --dump - http://localhost:8529/_document/9496015:13658604
    { "Hallo" : "World" }
    
    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 101
    
    { "error" : true, "message" : "document /_document/9496015:13658604 is been altered", "code" : 409}




'''`PUT /_document/ ''document-reference'' ?policy= ''policy'' `'''


As before, if  ''policy''  is `error`. If  ''pocily''  is `last`, then the last write will win.



    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14252313"
    content-length: 43
    
    > curl --data @- -X PUT --header \'etag: "13865833"\' --dump - http://localhost:8529/_document/9496015:13658604
    { "Hallo" : "Me" }
    
    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 101
    
    { "error" : true, "message" : "document /_document/9496015:13658604 is been altered", "code" : 409}
    
    > curl --data @- -X PUT --header \'etag: "13865833"\' --dump - http://localhost:8529/_document/9496015:13658604?policy=last
    { "Hallo" : "Me" }
    
    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14384917"
    content-length: 0




'''`PUT /_document/ ''document-reference'' ?_rev= ''etag'' `'''


You can also supply the etag using the parameter "_rev" instead of an "ETag" header.



    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14755542"
    content-length: 27
    
    {,"_id":"9496015:13658604"}
    
    > curl --data @- -X PUT --dump - http://localhost:8529/_document/9496015:13658604?_rev=1234567
    {}
    
    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 101
    
    { "error" : true, "message" : "document /_document/9496015:13658604 is been altered", "code" : 409}

 





'''`DELETE /_document/ ''document-reference'' `'''


Deletes the document referenced by  ''document-reference'' . If the document exists and could be deleted, then a HTTP 204 is returned.



    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14755542"
    content-length: 27
    
    {"_id":"9496015:13658604"}
    
    > curl -X DELETE --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 204 No Content
    content-type: text/plain;charset=utf-8
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 0
    



If the document does not exists, then a HTTP 404 is returned.



    > curl -X DELETE --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 404 Not Found
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 95
    
    { "error" : true, "message" : "document /_document/9496015:13658604 not found", "code" : 404}



If an etag is supplied in the "ETag" field, then the AvocadoDB checks that the revision of the document is equal to the etag. If there is a mismatch, then a HTTP 409 conflict is returned and no delete is performed.



    > curl -X GET --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 200 OK
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    etag: "14755542"
    content-length: 27
    
    {,"_id":"9496015:13658604"}
    
    > curl -X DELETE --header \'etag: "13865833"\' --dump - http://localhost:8529/_document/9496015:13658604
    HTTP/1.1 409 Conflict
    content-type: application/json
    connection: Keep-Alive
    server: triagens GmbH High-Performance HTTP Server
    content-length: 101
    
    { "error" : true, "message" : "document /_document/9496015:13658604 is been altered", "code" : 409}




'''`DELETE /_document/ ''document-reference'' ?policy= ''policy'' `'''


As before, if  ''policy''  is `error`. If  ''pocily''  is `last`, then the last write will win.


'''`DELETE /_document/ ''document-reference'' ?_rev= ''etag'' `'''


You can also supply the etag using the parameter "_rev" instead of an "ETag" header.