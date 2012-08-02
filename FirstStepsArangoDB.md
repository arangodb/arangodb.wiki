# First Steps with ArangoDB

<hr>

<ul><li><a href="FirstStepsArangoDB">First Steps with ArangoDB</a> <ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBServerStart">Starting the ArangoDB server</a> </li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBFirstSteps">First Steps using arangosh</a> </li></ul>
</li></ul>



<hr>

 

<a name="1FirstStepsArangoDBServerStart"></a>

## Starting the ArangoDB server

Create an empty directory, which will hold the database:

<tt>> mkdir /tmp/vocbase</tt>

First start the ArgangoDB server. You can start it as daemon and redirect the output to a file as follows:

<tt>> ./arangod --daemon --pid-file /tmp/arangod.pid --log.file /tmp/arangod.log /tmp/vocbase</tt>

This will start the ArangoDB server process, store its process identifier in the file <tt>/tmp/arangod.pid</tt> and write the output to <tt>/tmp/arangod.log</tt>. The database files will live in <tt>/tmp/vocbase</tt>.

<a name="1FirstStepsArangoDBFirstSteps"></a>

## First Steps using arangosh

<a name="1FirstStepsArangoDBConnecting"></a>

### Connecting to the server

Start the ArangoDB JavaScript shell.

    > ./arangosh
                                           _     
      __ _ _ __ __ _ _ __   __ _  ___  ___| |__  
     / _` | '__/ _` | '_ \ / _` |/ _ \/ __| '_ \ 
    | (_| | | | (_| | | | | (_| | (_) \__ \ | | |
     \__,_|_|  \__,_|_| |_|\__, |\___/|___/_| |_|
                           |___/                 
    
    Welcome to arangosh 0.5.0. Copyright (c) 2012 triAGENS GmbH.
    Using Google V8 3.9.4 JavaScript engine.
    Using READLINE 6.1.
    
    Connected to Arango DB 127.0.0.1:8529 Version 0.5.0
    
    ------------------------------------- Help -------------------------------------
    Predefined objects:                                                 
      arango:                                ArangoConnection           
      db:                                    ArangoDatabase             
    Example:                                                            
     > db._collections();                    list all collections       
     > db.<coll_name>.all();                 list all documents         
     > id = db.<coll_name>.save({ ... });    save a document            
     > db.<coll_name>.remove(<_id>);         delete a document          
     > db.<coll_name>.document(<_id>);       get a document             
     > help                                  show help pages            
     > helpQueries                           query help                 
     > exit                                                             
    arangosh>
 

This gives you a prompt, where you can issue JavaScript commands.

You might need to specify the endpoint, username and password in order to run the shell on your system. You can use the options --server.endpoint, --server.username and --server.password for this. If you do not specify a password, arangosh will prompt for one.

    > ./arangosh --server.endpoint tcp://127.0.0.1:8529 --server.username root


<a name="1FirstStepsArangoDBQuerying"></a>

### Querying

All documents are stored in collections. All collections are stored in a database.

    arangosh> db;
    [object ArangoDatabase]


Creating a collection is simple. You can use the <tt>_create</tt> method of the <tt>db</tt> variable.

    arangosh> db._create("example");
    [ArangoCollection 70628, "example" (status loaded)]


After the collection has been create you can easily access it using the path <tt>db.example</tt>. The collection currently shows as <tt>loaded</tt>, meaning that its loaded into memory. If you restart the server and access the collection again, it will now show as <tt>unloaded</tt>. You can also manually unload a collection

    arangosh> db.example.unload();
    arangosh> db.example;
    [ArangoCollection 70628, "example" (status unloaded)]


In order to create new documents in a collection, use the <tt>save</tt> operator. If the collection is currently unloaded, it will automatically be loaded into memory.

    arangosh> db.example.save({ Hallo : "World" });
    { error : false, _id : "70628/1512420", _rev : 1512420 }
    arangosh> db.example.save({ name : "Musterman", age : 29 });
    { error : false, _id : "70628/1774564", _rev : 1774564 }


In order to select all elements of a collection, one can use the <tt>all</tt> operator.

    arangosh> start_pretty_print();
    use pretty printing
    arangosh> db.example.all().toArray();
    [
      { 
        _id : "70628/1774564", 
        _rev : 1774564, 
        age : 29, 
        name : "Musterman"
       }, 
      { 
        _id : "70628/1512420", 
        _rev : 1512420, 
        Hallo : "World"
       }
    ]


This will select and print all documents. 


