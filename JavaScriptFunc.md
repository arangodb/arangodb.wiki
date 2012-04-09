# JavaScript Functions

<a name="1JSFDatabaseSelection"></a>

## Database Selection

<a href="group#wiki-#wiki-VocBase#wiki-1ga60b56e15398204693dc5ac3f674ac13d">db</a>.<em>database</em>

<a name="1JSFDatabases"></a>

## Database Functions

<b>parameter()</b>

Returns an object containing all collection parameters.

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li><li><tt>journalSize</tt> : The size of the journal in bytes.</li></ul>


<b>parameter(<em>parameter-array</em>)</b>

Changes the collection parameters.

<b>Examples</b>



Read all parameters

    avocado> db.examples.parameter();
    {
     "waitForSync" : false,
     "journalSize" : 134217728 
    }


Change a parameter

    avocado> db.examples.parameter({ waitForSync : true });
    {
     "waitForSync" : true,
     "journalSize" : 134217728
    }
 




<a name="1JSFDocument"></a>

### Database Document Functions

<b><em>collection</em>.delete(<em>document</em>)</b>

Deletes a document. If there is revision mismatch, then an error is thrown.

<b>delete(<em>document</em>, true)</b>

Deletes a document. If there is revision mismatch, then mismatch is ignored and document is deleted. The function returns <tt>true</tt> if the document existed and was deleted. It returns <tt>false</tt>, if the document was already deleted.

<b><em>collection</em>.delete(<em>document-handle</em>, <em>data</em>)</b>

As before. Instead of document a <em>document-handle</em> can be passed as first argument.

<b>Examples</b>



Delete a document:

    avocado> a1 = db.example.save({ a : 1 });
    { "_id" : "116308/3449537", "_rev" : 3449537 }
    avocado> db.example.document(a1);
    { "_id" : "116308/3449537", "_rev" : 3449537, "a" : 1 }
    avocado> db.example.delete(a1);
    true
    avocado> db.example.document(a1);
    JavaScript exception in file \'(avocado)\' at 1,12: [AvocadoError 1202: document not found: document not found]
    !db.example.document(a1);
    !           ^


Delete a document with a conflict:

    avocado> a1 = db.example.save({ a : 1 });
    { "_id" : "116308/3857139", "_rev" : 3857139 }
    avocado> a2 = db.example.replace(a1, { a : 2 });
    { "_id" : "116308/3857139", "_rev" : 3922675, "_oldRev" : 3857139 }
    avocado> db.example.delete(a1);
    JavaScript exception in file \'(avocado)\' at 1,18: [AvocadoError 1200: conflict: cannot delete document]
    !db.example.delete(a1);
    !                 ^
    avocado> db.example.delete(a1, true);
    true
    avocado> db.example.document(a1);
    JavaScript exception in file \'(avocado)\' at 1,12: [AvocadoError 1202: document not found: document not found]
    !db.example.document(a1);
    !           ^
 




<b><em>collection</em>.replace(<em>document</em>, <em>data</em>)</b>

Replaces an existing <em>document</em>. The <em>document</em> must be a document in the current collection. This document is than replaced with the <em>data</em> given as second argument.

The method returns a document with the attributes <tt>_id</tt>, <tt>_rev</tt> and <tt>_oldRev</tt>. The attribute <tt>_id</tt> contains the document handle of the updated document, the attribute <tt>_rev</tt> contains the document revision of the updated document, the attribute <tt>_oldRev</tt> contains the revision of the old (now replaced) document.

If there is a conflict, i. e. if the revision of the <tt>document</tt> does not match the revision in the collection, then an error is thrown.

<b><em>collection</em>.replace(<em>document</em>, <em>data</em>, true)</b>

As before, but in case of a conflict, the conflict is ignored and the old document is overwritten.

<b><em>collection</em>.replace(<em>document-handle</em>, <em>data</em>)</b>

As before. Instead of document a <em>document-handle</em> can be passed as first argument.

<b>Examples</b>



Create and update a document:

    avocado> a1 = db.example.save({ a : 1 });
    { "_id" : "1432124/3903044", "_rev" : 3903044 }
    avocado> a2 = db.example.replace(a1, { a : 2 });
    { "_id" : "1432124/3903044", "_rev" : 3968580, "_oldRev" : 3903044 }
    avocado> a3 = db.example.replace(a1, { a : 3 });
    JavaScript exception in file \'(avocado)\' at 1,17: [AvocadoError 1200: conflict: cannot replace document]
    !a3 = db.example.replace(a1, { a : 3 })
    !                ^
    avocado> a4 = db.example.replace(a1, { a : 4 }, true);
    { "_id" : "1432124/3903044", "_rev" : 4034116, "_oldRev" : 3968580 }


Use a document handle:

    avocado> a5 = db.example.replace("1432124/3903044", { a : 5 });
    { "_id" : "1432124/3903044", "_rev" : 4099652, "_oldRev" : 4034116 }
 




<b><em>collection</em>.save(<em>data</em>)</b>

Creates a new document in the <em>collection</em> from the given <em>data</em>. The <em>data</em> must be an hash array. It must not contain attributes starting with <tt>_</tt>.

The method returns a document with the attributes <tt>_id</tt> and <tt>_rev</tt>. The attribute <tt>_id</tt> contains the document handle of the newly created document, the attribute <tt>_rev</tt> contains the document revision.

<b>Examples</b>



    avocado> db.example.save({ Hallo : "World" })
    { "_id" : "1432124/3175486", "_rev" : 3175486 }
 




<b>save(<em>from</em>, <em>to</em>, <em>document</em>)</b>

Saves a new edge and returns the document-handle. <em>from</em> and <em>to</em> must be documents or document references.

    avocado> id = db.examples.save({ Hallo : "World" });
    "148759:5437094"
    
    avocado> db.examples.document(id);
    { "Hallo" : "World", "_id" : "148759:5437094" }
 




<a name="1JSFIndex"></a>

### Database Index Functions

<b>dropIndex(<em>index-identifier</em>)</b>

Drops the index. If the index does not exists, then <tt>false</tt> is returned. If the index existed and was dropped, then <tt>true</tt> is returned.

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
 




<b>ensureGeoIndex(<em>location</em>)</b>

Creates a geo-spatial index on all documents using <em>location</em> as path to the coordinates. The value of the attribute must be a list with at least two double values. The list must contain the latitude (first value) and the longitude (second value). All documents, which do not have the attribute path or with value that are not suitable, are ignored.

In case that the index was successfully created, the index indetifier is returned.

<b>ensureGeoIndex(<em>location</em>, <tt>true</tt>)</b>

As above which the exception, that the order within the list is longitude followed by latitude. This corresponds to the format described in

[http://geojson.org/geojson-spec.html#positions](http://geojson.org/geojson-spec.html#positions)

<b>ensureGeoIndex(<em>latitude</em>, <em>longitude</em>)</b>

Creates a geo-spatial index on all documents using <em>latitude</em> and <em>longitude</em> as paths the latitude and the longitude. The value of the attribute <em>latitude</em> and of the attribute <em>longitude</em> must a double. All documents, which do not have the attribute paths or which values are not suitable, are ignored.

In case that the index was successfully created, the index indetifier is returned.

<b>Examples</b>



Create an geo index for a list attribute:

    avocado> db.geo.ensureGeoIndex("loc");
    162534834
    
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
    23735273
    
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
 




copydetails JS_EnsureUniqueConstraintVocbaseCol

<b>ensureHashIndex(<em>field1</em>, <em>field2</em>, ..., <em>fieldn</em>)</b>

Creates a non-unique hash index on all documents using attributes as paths to the fields. At least one attribute must be given. All documents, which do not have the attribute path or with one or more values that are not suitable, are ignored.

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
 




<b>getIndexes()</b>

Returns a list of all indexes defined for the collection.

    avocado> db.examples.getIndexes();
    [
     { "iid" : 4701883, "type" : "geo", "location" : "work" },
     { "iid" : 4545321, "type" : "geo", "location" : "home" }
    ]
 




<a name="1JSFQueries"></a>

## Query Functions

<a name="1JSFQueryBuilding"></a>

### Query Building Functions

A complete list of the available query building functions can be found <a href="SimpleQueries">here</a>.




<a name="1JSFQueryExecuting"></a>

### Query Execution Functions

<a name="1JSFGlobal"></a>

## Global Functions

<b>internal.execute(<em>script</em>, <em>sandbox</em>, <em>filename</em>)</b>

Executes the <em>script</em> with the <em>sandbox</em> as context. Global variables assigned inside the <em>script</em>, will be visible in the <em>sandbox</em> object after execution. The <em>filename</em> is used for displaying error messages.

If <em>sandbox</em> is undefined, then <tt>execute</tt> uses the current context. 




<b>internal.load(<em>filename</em>)</b>

Reads in a files and executes the contents in the current context. 




<b>internal.logLevel()</b>

Returns the current log-level as string.

    avocado> logLevel();
    "info"


<b>internal.logLevel(<em>level</em>)</b>

Changes the current log-level. Valid log-level are:

<ul><li>fatal</li><li>error</li><li>warning</li><li>info</li><li>debug</li><li>trace</li></ul>


    avocado> logLevel("debug");
    "debug"
 




<b>internal.output(<em>string1</em>, <em>string2</em>, <em>string3</em>, ...)</b>

Outputs the arguments to standard output.

    avocado> output("Hallo", " ", "World", "\\n");
    Hallo World
 




<b>print(<em>arg1</em>, <em>arg2</em>, <em>arg3</em>, ...)</b>

Only available in shell mode.

Prints the arguments. If an argument is an object having a function <tt>_PRINT</tt>, then this function is called. Otherwise <tt>toJson</tt> is used. A final newline is printed

    avocado> var a = { "Hallo" : "World" };
    
    avocado> var b = { "Hallo" : "World" };
    avocado> b.PRINT = function() { output(this.Hallo); };
    function () { output(this.Hallo); }
    
    avocado> print(a);
    { "Hallo" : "World" }
    
    avocado> print(b);
    World
    
    avocado> print(a, b);
    { "Hallo" : "World" }World
 




<b>processCsvFile(<em>filename</em>, <em>callback</em>)</b>

Processes a CSV file. The <em>callback</em> function is called for line in the file. The seperator is <tt>,</tt> and the quote is <tt>"</tt>.

Create the input file <tt>csv.txt</tt>

    hallo;world;1;2;false
    hugo;egon;one;two;1


If you use <tt>processCsvFile</tt> on this file, you get

    avocado> processCsvFile("csv.txt", function(line, pos) { output(pos, ": ", line, "\\n"); });
    0: hallo;world;1;2;false
    1: hugo;egon;one;two;1


<b>processCsvFile(<em>filename</em>, <em>callback</em>, <em>options</em>)</b>

Processes a CSV file. The <em>callback</em> function is called for line in the file. The <em>options</em> argument must be an object. The value of <tt>seperator</tt> sets the seperator character and <tt>quote</tt> the quote character. 




<b>processJsonFile(<em>filename</em>, <em>callback</em>)</b>

Processes a JSON file. The file must contain the JSON objects each on its own line. The <em>callback</em> function is called for each object.

Create the input file <tt>json.txt</tt>

    { "a" : 1, "b" : false }
    { "a" : 2, "c" : true }


If you use <tt>processJsonFile</tt> on this file, you get

    avocado> processJsonFile("json.txt", function(line, pos) { output(pos, ": ", toJson(line), "\\n"); });
    0: { "a" : 1, "b" : false }
    1: { "a" : 2, "c" : true }
 




<b>internal.read(<em>filename</em>)</b>

Reads in a files and returns the content as string. 




<b>internal.time()</b>

Returns the current time in seconds.

    avocado> time();
    1320574890.733971
    
    avocado> time();
    1320574901.318164
 


 


