# The Arango Shell

<hr>

<ul><li><a href="UserManualArangosh">The Arango Shell</a>  </li></ul>



<hr>

 

<a name="1UserManualArangoshOutput"></a>

## Arango Shell Output

In general the Arango Shells prints its as output to standard output channel using the JSON stringifier.

<pre> arangosh> db.five.all().toArray();
 [{ _id : "2223655/3665447", _rev : 3665447, name : "one" }, 
 { _id : "2223655/3730983", _rev : 3730983, name : "two" }, 
 { _id : "2223655/3862055", _rev : 3862055, name : "four" }, 
 { _id : "2223655/3993127", _rev : 3993127, name : "three" }]
</pre>

<hr>

<tt><b>start_pretty_print()</b></tt><hr>

 While the standard JSON stringifier is very concise it is hard to read. Calling the function <tt>start_pretty_print</tt> will enable the pretty printer which formats the output in a human readable way.

<pre> arangosh> start_pretty_print();
 using pretty printing
 arangosh> db.five.all().toArray();
 [
   { 
     _id : "2223655/3665447", 
     _rev : 3665447, 
     name : "one"
    }, 
   { 
     _id : "2223655/3730983", 
     _rev : 3730983, 
     name : "two"
    }, 
   { 
     _id : "2223655/3862055", 
     _rev : 3862055, 
     name : "four"
    }, 
   { 
     _id : "2223655/3993127", 
     _rev : 3993127, 
     name : "three"
    }
 ]
</pre>

<hr>

<tt><b>start_pretty_print()</b></tt><hr>

 The functions disable the pretty printer, switching back to the standard JSON output format. 


