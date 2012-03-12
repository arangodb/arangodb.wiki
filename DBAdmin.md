# Database Administration

<hr>

<ol><li>
<a href="DBAdmin#wiki-1DBAdminDurability">Durability</a>
</li><li>
<a href="DBAdmin#wiki-1DBAdminIndex">Index Management</a>
<ol><li>
<a href="DBAdmin#wiki-1DBAdminIndexGeo">Geo Indexes</a>
</li></ol>
</li></ol>



<hr>



<a name="1DBAdminDurability"></a>
## Durability

<a name="1DBAdminDurability1"></a>
### Mostly Memory/Durability

Database documents are stored in the memory-memory-mapped files are used
to store them. The operating system has the advantageous option to
decide swapping sparsely used areas out of the main memory. Per default,
these memory-mapped files are synced frequently - advantageously storing
all documents securely at once (durability).

<a name="1DBAdminDurability2"></a>
### AppendOnly/MVCC

Instead of overwriting existing documents, a completely new version of
the document is generated. The two benefits are:

<ul><li>
Objects can be stored coherently and compactly in the main memory.
</li><li>
Objects are preserved-isolated writing and reading transactions allow
accessing these objects for parallel operations.
</li></ul>


The system collects obsolete versions as garbage, recognizing them as
forsaken. Garbage collection is asynchronous and runs parallel to other
processes.

<a name="1DBAdminDurability3"></a>
### Configuration

<b>parameter()</b>

Returns an object containing all collection parameters.

<ul><li>
<tt>waitForSync</tt>: If <tt>true</tt> creating a document will only
return after the data was synced to disk.
</li><li>
<tt>journalSize</tt> : The size of the journal in bytes.
</li></ul>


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

<a name="1DBAdminIndex"></a>
## Index Management

<a name="1DBAdminIndexHash"></a>
### Hash Indexes

<a name="1DBAdminIndexGeo"></a>
### Geo Indexes

<b>ensureGeoIndex(<em>location</em>)</b>

Creates a geo-spatial index on all documents using <em>location</em> as
path to the coordinates. The value of the attribute must be a list with
at least two double values. The list must contain the latitiude (first
value) and the longitude (second value). All documents, which do not
have the attribute path or with value that are not suitable, are
ignored.

In case that the index was successfully created, the index indetifier is
returned.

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
