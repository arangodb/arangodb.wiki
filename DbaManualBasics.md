# Administrating ArangoDB

<ul><li><a href="DbaManualBasics">Administrating ArangoDB</a> <ul><li><a href="DbaManualBasics#wiki-1DbaManualBasicsDurability">Mostly Memory/Durability</a> </li><li><a href="DbaManualBasics#wiki-1DbaManualBasicsMvcc">AppendOnly/MVCC</a> </li><li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfig">Configuration</a> <ul><li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfigGlobal">Global Configuration</a> </li><li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfigCollection">Per Collection Configuration</a> </li></ul>
</li></ul>
</li></ul>


  

<a name="1DbaManualBasicsDurability"></a>

## Mostly Memory/Durability

Database documents are stored in memory-mapped files. Per default, these memory-mapped files are synced regularly but not instantly. This is often a good tradeoff between storage performance and durability. If this level of durabiity is too low for an application, the server can also sync all modifications to disk instantly. This will give full durability but will come with a performance penalty as each data modification will trigger a sync I/O operation.

<a name="1DbaManualBasicsMvcc"></a>

## AppendOnly/MVCC

Instead of overwriting existing documents, a completely new version of the document is generated. The two benefits are:

<ul><li>Objects can be stored coherently and compactly in the main memory.</li><li>Objects are preserved-isolated writing and reading transactions allow accessing these objects for parallel operations.</li></ul>


The system collects obsolete versions as garbage, recognizing them as forsaken. Garbage collection is asynchronous and runs parallel to other processes.

<a name="1DbaManualBasicsConfig"></a>

## Configuration

<a name="1DbaManualBasicsConfigGlobal"></a>

### Global Configuration

There are certain default values, which you can store in the configuration file or supply on the command line.

 XMLMISSING --database.maximal-journal-size  XMLMISSING size XMLMISSING  XMLMISSING 

Maximal size of journal in bytes. Can be overwritten when creating a new collection. Note that this also limits the maximal size of a single document.

The default is <tt>32MB</tt>. 



 XMLMISSING --database.force-sync-shapes  XMLMISSING boolean XMLMISSING  XMLMISSING 

Force syncing of shape data to disk when writing shape information. If turned off, syncing will still happen for shapes of collections that have a waitForSync value of <tt>true</tt>. If turned on, syncing of shape data will always happen, regards of the value of waitForSync.

The default is <tt>true</tt>. 



<a name="1DbaManualBasicsConfigCollection"></a>

### Per Collection Configuration

You can configure the durability behavior on a per collection basis. Use the ArangoDB shell to change these properties.

 XMLMISSING  XMLMISSING collection XMLMISSING .properties() XMLMISSING 

Returns an object containing all collection properties.

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li></ul>


<ul><li><tt>journalSize</tt> : The size of the journal in bytes.</li></ul>


 XMLMISSING  XMLMISSING collection XMLMISSING .properties( XMLMISSING properties XMLMISSING ) XMLMISSING 

Changes the collection properties.  XMLMISSING properties XMLMISSING  must be a object with one or more of the following attribute(s):

<ul><li><tt>waitForSync</tt>: If <tt>true</tt> creating a document will only return after the data was synced to disk.</li></ul>


<ul><li><tt>journalSize</tt> : The size of the journal in bytes.</li></ul>


Note that it is not possible to change the journal size after the journal or datafile has been created. Changing this parameter will only effect newly created journals. Also note that you cannot lower the journal size to less then size of the largest document already stored in the collection.



Read all properties

    arango> db.examples.properties()
    { "waitForSync" : false, "journalSize" : 33554432 }


Change a property

    arango> db.examples.properties({ waitForSync : false })
    { "waitForSync" : false, "journalSize" : 33554432 }
 

 


