# The Arango Shell

 <a href="FirstStepsArangoDB">prev</a> | <a href="UserManual">home</a> | <a href="UserManualWebInterface">next</a> 


<ul><li><a href="UserManualArangosh">The Arango Shell</a> </li>
</ul>


 

<a name="1UserManualArangoshOutput"></a>

## Arango Shell Output 

In general the Arango Shells prints its as output to standard output channel using the JSON stringifier. 

    arangosh> db.five.all().toArray();
    [{ _id : "2223655/3665447", _rev : "3665447", name : "one" }, 
    { _id : "2223655/3730983", _rev : "3730983", name : "two" }, 
    { _id : "2223655/3862055", _rev : "3862055", name : "four" }, 
    { _id : "2223655/3993127", _rev : "3993127", name : "three" }]


 <tt>start_pretty_print()</tt>

While the standard JSON stringifier is very concise it is hard to read. Calling the function <tt>start_pretty_print</tt> will enable the pretty printer which formats the output in a human readable way. 

    arangosh> start_pretty_print();
    using pretty printing
    arangosh> db.five.all().toArray();
    [
      { 
        _id : "2223655/3665447", 
        _rev : "3665447", 
        name : "one"
       }, 
      { 
        _id : "2223655/3730983", 
        _rev : "3730983", 
        name : "two"
       }, 
      { 
        _id : "2223655/3862055", 
        _rev : "3862055", 
        name : "four"
       }, 
      { 
        _id : "2223655/3993127", 
        _rev : "3993127", 
        name : "three"
       }
    ]


 <tt>stop_pretty_print()</tt>

The functions disable the pretty printer, switching back to the standard JSON output format. 


