# Database Administration

<hr>

 <ol><li><a href="DBAdmin#wiki-1DBAdminDurability">Durability</a>  </li><li><a href="DBAdmin#wiki-1DBAdminIndex">Index Management</a> <ol><li><a href="DBAdmin#wiki-1DBAdminIndexGeo">Geo Indexes</a> </li></ol>
</li></ol>



 <hr>



<a name="1DBAdminDurability"></a>

## Durability

<a name="1DBAdminDurability1"></a>

### Mostly Memory/Durability

Database documents are stored in the memory-memory-mapped files are used to store them. The operating system has the advantageous option to decide swapping sparsely used areas out of the main memory. Per default, these memory-mapped files are synced frequently - advantageously storing all documents securely at once (durability).

<a name="1DBAdminDurability2"></a>

### AppendOnly/MVCC

Instead of overwriting existing documents, a completely new version of the document is generated. The two benefits are:

<ul><li>Objects can be stored coherently and compactly in the main memory.</li><li>Objects are preserved-isolated writing and reading transactions allow accessing these objects for parallel operations.</li></ul>


The system collects obsolete versions as garbage, recognizing them as forsaken. Garbage collection is asynchronous and runs parallel to other processes.

<a name="1DBAdminDurability3"></a>

### Configuration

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
 




<a name="1DBAdminIndex"></a>

## Index Management

<a name="1DBAdminIndexHash"></a>

### Hash Indexes

copydetails JS_EnsureHashIndexVocbaseCol

<a name="1DBAdminIndexGeo"></a>

### Geo Indexes

copydetails JS_EnsureGeoIndexVocbaseCol 


