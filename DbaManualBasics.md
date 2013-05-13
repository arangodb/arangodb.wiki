# Administrating ArangoDB

 prev | <a href="DbaManual">home</a> | <a href="HandlingIndexes">next</a> 
<ul><li><a href="DbaManualBasics">Administrating ArangoDB</a>
<ul><li><a href="DbaManualBasics#wiki-1DbaManualBasicsDurability">Mostly Memory/Durability </a></li>
<li><a href="DbaManualBasics#wiki-1DbaManualBasicsMvcc">AppendOnly/MVCC </a></li>
<li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfig">Configuration </a>
<ul><li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfigGlobal">Global Configuration </a></li>
<li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfigCollection">Per Collection Configuration </a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1DbaManualBasicsDurability"></a>

## Mostly Memory/Durability 

Database documents are stored in memory-mapped files. Per default, these memory-mapped files are synced regularly but not instantly. This is often a good tradeoff between storage performance and durability. If this level of durabiity is too low for an application, the server can also sync all modifications to disk instantly. This will give full durability but will come with a performance penalty as each data modification will trigger a sync I/O operation.

<a name="1DbaManualBasicsMvcc"></a>

## AppendOnly/MVCC 

Instead of overwriting existing documents, a completely new version of the document is generated. The two benefits are:


<ul><li>Objects can be stored coherently and compactly in the main memory.</li>
<li>Objects are preserved-isolated writing and reading transactions allow accessing these objects for parallel operations.</li>
</ul>


The system collects obsolete versions as garbage, recognizing them as forsaken. Garbage collection is asynchronous and runs parallel to other processes.

<a name="1DbaManualBasicsConfig"></a>

## Configuration 

<a name="1DbaManualBasicsConfigGlobal"></a>

### Global Configuration 

There are certain default values, which you can store in the configuration file or supply on the command line.

 <tt>--database.maximal-journal-size  <tt>size</tt> </tt>

Maximal size of journal in bytes. Can be overwritten when creating a new collection. Note that this also limits the maximal size of a single document.

The default is <tt>32MB</tt>. 



 <tt>--database.force-sync-shapes  <tt>boolean</tt> </tt>

Force syncing of shape data to disk when writing shape information. If turned off, syncing will still happen for shapes of collections that have a waitForSync value of <tt>true</tt>. If turned on, syncing of shape data will always happen, regardless of the value of waitForSync.

The default is <tt>true</tt>. 



<a name="1DbaManualBasicsConfigCollection"></a>

### Per Collection Configuration 

You can configure the durability behavior on a per collection basis. Use the ArangoDB shell to change these properties.

 <tt> <tt>collection</tt>.properties() </tt>

Returns an object containing all collection properties.


<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li>
</ul>



<ul><li><tt>journalSize</tt> : The size of the journal in bytes.</li>
</ul>



<ul><li><tt>isVolatile</tt>: If <tt>true</tt> then the collection data will be kept in memory only and ArangoDB will not write or sync the data to disk.</li>
</ul>



<ul><li><tt>keyOptions</tt> (optional) additional options for key generation. This is a JSON array containing the following attributes (note: some of the attributes are optional):
<ul><li><tt>type</tt>: the type of the key generator used for the collection.</li>
<li><tt>allowUserKeys</tt>: if set to <tt>true</tt>, then it is allowed to supply own key values in the <tt>_key</tt> attribute of a document. If set to <tt>false</tt>, then the key generator will solely be responsible for generating keys and supplying own key values in the <tt>_key</tt> attribute of documents is considered an error.</li>
<li><tt>increment</tt>: increment value for <tt>autoincrement</tt> key generator. Not used for other key generator types.</li>
<li><tt>offset</tt>: initial offset value for <tt>autoincrement</tt> key generator. Not used for other key generator types.</li>
</ul>
</li>
</ul>


 <tt> <tt>collection</tt>.properties( <tt>properties</tt>) </tt>

Changes the collection properties.  <tt>properties</tt> must be a object with one or more of the following attribute(s):


<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li>
</ul>



<ul><li><tt>journalSize</tt> : The size of the journal in bytes.</li>
</ul>


Note that it is not possible to change the journal size after the journal or datafile has been created. Changing this parameter will only effect newly created journals. Also note that you cannot lower the journal size to less then size of the largest document already stored in the collection.

Note: some other collection properties, such as <tt>type</tt>, <tt>isVolatile</tt>, or <tt>keyOptions</tt> cannot be changed once the collection is created.



Read all properties



    arango> db.examples.properties()
    { "waitForSync" : false, "journalSize" : 33554432, "isVolatile" : false }


Change a property



    arango> db.examples.properties({ waitForSync : false })
    { "waitForSync" : false, "journalSize" : 33554432, "isVolatile" : false }
 

 


