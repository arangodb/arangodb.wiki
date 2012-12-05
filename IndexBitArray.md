# BitArray Indexes

<ul><li><a href="IndexBitArray">BitArray Indexes</a><ul><li><a href="IndexBitArray#wiki-1IndexBitArrayIntro">Introduction to Bit-Array Indexes </a></li><li><a href="IndexBitArray#wiki-1IndexBitArrayShell">Accessing BitArray Indexes from the Shell </a><ul><li><a href="IndexBitArray#wiki-1IndexBitArrayShellEnsureBitarray">collection.ensureBitarray</a> </li></ul>
</li></ul>
</li></ul>


  

<a name="1IndexBitArrayIntro"></a>

## Introduction to Bit-Array Indexes 

It is possible to define a bit-array index on one or more attributes (or paths) of a documents.

<a name="1IndexBitArrayShell"></a>

### Accessing BitArray Indexes from the Shell 

<a name="1IndexBitArrayShellEnsureBitarray"></a>
 XMLMISSING  XMLMISSING collection XMLMISSING .ensureBitarray( XMLMISSING field1 XMLMISSING ,  XMLMISSING value1 XMLMISSING ,  XMLMISSING field2 XMLMISSING ,  XMLMISSING value2 XMLMISSING , ...,  XMLMISSING fieldn XMLMISSING ,  XMLMISSING valuen XMLMISSING ) XMLMISSING 

Creates a bitarray index on documents using attributes as paths to the fields ( XMLMISSING field1 XMLMISSING ,...,  XMLMISSING fieldn XMLMISSING ). A value ( XMLMISSING value1 XMLMISSING ,..., XMLMISSING valuen XMLMISSING ) consists of an array of possible values that the field can take. At least one field and one set of possible values must be given.

All documents, which do not have <em>all</em> of the attribute paths are ignored (that is, are not part of the bitarray index, they are however stored within the collection). A document which contains all of the attribute paths yet has one or more values which are <em>not</em> part of the defined range of values will be rejected and the document will not inserted within the collection. Note that, if a bitarray index is created subsequent to any documents inserted in the given collection, then the creation of the index will fail if one or more documents are rejected (due to attribute values being outside the designated range).

In case that the index was successfully created, the index identifier is returned.

In the example below we create a bitarray index with one field and that field can have the values of either <tt>0</tt> or <tt>1</tt>. Any document which has the attribute <tt>x</tt> defined and does not have a value of <tt>0</tt> or <tt>1</tt> will be rejected and therefore not inserted within the collection. Documents without the attribute <tt>x</tt> defined will not take part in the index.

<pre>arango> arangod> db.example.ensureBitarray("x", [0,1]);
{ 
  "id" : "2755894/3607862", 
  "unique" : false, 
  "type" : "bitarray", 
  "fields" : [["x", [0, 1]]], 
  "undefined" : false, 
  "isNewlyCreated" : true 
}
</pre>

In the example below we create a bitarray index with one field and that field can have the values of either <tt>0</tt>, <tt>1</tt> or <em>other</em> (indicated by <tt>[]</tt>). Any document which has the attribute <tt>x</tt> defined will take part in the index. Documents without the attribute <tt>x</tt> defined will not take part in the index.

<pre>arangod> db.example.ensureBitarray("x", [0,1,[]]);
{ 
  "id" : "2755894/4263222", 
  "unique" : false, 
  "type" : "bitarray", 
  "fields" : [["x", [0, 1, [ ]]]], 
  "undefined" : false, 
  "isNewlyCreated" : true
}
</pre>

In the example below we create a bitarray index with two fields. Field <tt>x</tt> can have the values of either <tt>0</tt> or <tt>1</tt>; while field <tt>y</tt> can have the values of <tt>2</tt> or <tt>"a"</tt>. A document which does not have <em>both</em> attributes <tt>x</tt> and <tt>y</tt> will not take part within the index. A document which does have both attributes <tt>x</tt> and <tt>y</tt> defined must have the values <tt>0</tt> or <tt>1</tt> for attribute <tt>x</tt> and <tt>2</tt> or <tt>a</tt> for attribute <tt>y</tt>, otherwise the document will not be inserted within the collection.

<pre>arangod> db.example.ensureBitarray("x", [0,1], "y", [2,"a"]);
{ 
  "id" : "2755894/5246262", 
  "unique" : false, 
  "type" : "bitarray", 
  "fields" : [["x", [0, 1]], ["y", [0, 1]]], 
  "undefined" : false, 
  "isNewlyCreated" : false 
}
</pre>

In the example below we create a bitarray index with two fields. Field <tt>x</tt> can have the values of either <tt>0</tt> or <tt>1</tt>; while field <tt>y</tt> can have the values of <tt>2</tt>, <tt>"a"</tt> or <em>other</em> . A document which does not have <em>both</em> attributes <tt>x</tt> and <tt>y</tt> will not take part within the index. A document which does have both attributes <tt>x</tt> and <tt>y</tt> defined must have the values <tt>0</tt> or <tt>1</tt> for attribute <tt>x</tt> and any value for attribute <tt>y</tt> will be acceptable, otherwise the document will not be inserted within the collection.

<pre>arangod> db.example.ensureBitarray("x", [0,1], "y", [2,"a",[]]);
{ 
  "id" : "2755894/5770550", 
  "unique" : false, 
  "type" : "bitarray", 
  "fields" : [["x", [0, 1]], ["y", [2, "a", [ ]]]], 
  "undefined" : false, 
  "isNewlyCreated" : true
}
</pre> 

 


