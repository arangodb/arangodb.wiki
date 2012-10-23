# First Steps with ArangoDB

(<a href="UserManualBasics">prev</a> | <a href="UserManual">home</a> | <a href="UserManualArangosh">next</a>)

<hr>

<ul><li><a href="FirstStepsArangoDB">First Steps with ArangoDB</a><ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBIntro">What is ArangoDB? </a></li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBServerStart">Getting Familiar with ArangoDB </a></li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBFirstSteps">Exploring Collections and Documents </a><ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBConnecting">Starting the JavaScript shell </a></li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBQuerying">Querying For Documents </a> </li></ul>
</li></ul>
</li></ul>


 <hr>

 

<a name="1FirstStepsArangoDBIntro"></a>

## What is ArangoDB? 

ArangoDB is a universal open-source database with a flexible data model for documents, graphs, and key-values. You can easily build high performance applications using a convenient sql-like query language or JavaScript/Ruby extensions.

The database server <tt>arangod</tt> stores all documents and serves them using a REST interface. There are driver for all major language like Ruby, Python, PHP, JavaScript, and Perl. In the following sections we will use the JavaScript shell to communicate with the database and demonstrate some of ArangoDB's features using JavaScript.

Key features include:

<ul><li><em>Schema-free schemata</em> let you combine the space efficiency of MySQL with the performance power of NoSQL</li><li>Use ArangoDB as an <em>application server</em> and fuse your application and database together for maximal throughput</li><li><em>JavaScript for all:</em> no language zoo, you can use one language from your browser to your back-end</li><li><em>Flexible data modeling:</em> model your data as combination of key-value pairs, documents or graphs - perfect for social relations</li><li><em>Free index choice:</em> use the correct index for your problem, be it a skip list or a n-gram search</li><li><em>Configurable durability:</em> let the application decide if it needs more durability or more performance</li><li><em>No-nonsense storage:</em> ArangoDB uses all of the power of modern storage hardware, like SSD and large caches</li><li>It is open source (<em>Apache Licence 2.0</em>)</li></ul>


For more in-depth information

<ul><li>read more on the [design goals of ArangoDB](http://www.arangodb.org/2012/03/07/avocadodbs-design-objectives)</li><li>[watch the video](http://vimeo.com/36411892) - Martin Schoenert, architect of ArangoDB, gives an introduction of what the ArangoDB project is about</li><li>or give it a  [try](http://www.arangodb.org/try) </li></ul>


<a name="1FirstStepsArangoDBServerStart"></a>

## Getting Familiar with ArangoDB 

First of all download and install the corresponding RPM or Debian package or use homebrew on the MacOS X. See the [installation manual](InstallManual.html) for more details. In case you just want to experiment with ArangoDB you can use the [on-line](http://www.arangodb.org/try) demo without installing ArangoDB locally.

For Linux:

<ul><li>visit the official ArangoDB download page at [http://www.arangodb.org/download](http://www.arangodb.org/download) and download the correct package for you Linux distribution</li></ul>


<ul><li>install the package using you favorite package manager</li></ul>


<ul><li>start up the database server, normally this is down by executing <tt>/etc/init.d/arangod start</tt>. The exact command depends on your Linux distribution</li></ul>


For MacOS X:

<ul><li>execute <tt>brew install arangodb</tt></li></ul>


<ul><li>and start the server using <tt>/usr/local/sbin/arangod &</tt></li></ul>


After these steps there should be a running instance of <tt>arangod</tt> - the ArangoDB database server.     > ps auxw | fgrep arangod
    arangodb 14536 0.1 0.6 5307264 23464 s002 S 1:21pm 0:00.18 /usr/local/sbin/arangod


If there is no such process, check the log file <tt>/var/log/arangodb/arangod.log</tt> for errors.

<a name="1FirstStepsArangoDBFirstSteps"></a>

## Exploring Collections and Documents 

ArangoDB is a database that serves documents to clients.

<ul><li>A <em>document</em> contains zero or more attributes, each of these attribute has a value. A value can either be a atomic type, i. e., integer, strings, boolean or a list or an embedded document. Documents are normally represented as JSON objects.</li></ul>


<ul><li>Documents are grouped into <em>collections</em>. A collection can contains zero or more documents.</li></ul>


<ul><li><em>Queries</em> are used to extract documents based on filtere criterias; queries can be as simple as a query by-example or as complex as a joins using many collections or graph structures.</li></ul>


<ul><li><em>Cursors</em> are used to iterate over the result of a query.</li></ul>


<ul><li><em>Indexes</em> are used to speed up of searches; there are various different types of indexes like hash indexes, geo-indexes, bit-indexes.</li></ul>


If you are familiar with RDBMS then it is safe to compare collections to tables and documents to rows. However, bringing structure to the "rows" has many advantages - as you will see later.

<a name="1FirstStepsArangoDBConnecting"></a>

### Starting the JavaScript shell 

The easiest way to connect to the database is the JavaScript shell <tt>arangosh</tt>. You can either start it from the command-line or as an embedded version in the browser. Using the command-line tool has the advantage that you can use auto-completion.     > arangosh --server.password ""
                                           _     
      __ _ _ __ __ _ _ __   __ _  ___  ___| |__  
     / _` | '__/ _` | '_ \ / _` |/ _ \/ __| '_ \ 
    | (_| | | | (_| | | | | (_| | (_) \__ \ | | |
     \__,_|_|  \__,_|_| |_|\__, |\___/|___/_| |_|
                           |___/                 
    
    Welcome to arangosh 1.x.y. Copyright (c) 2012 triAGENS GmbH.
    Using Google V8 3.9.4 JavaScript engine.
    Using READLINE 6.1.
    
    Connected to Arango DB 127.0.0.1:8529 Version 1.x.y
    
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

The standard setup does not require a password. Depending on you setup, you might need to specify the endpoint, username and password in order to run the shell on your system. You can use the options <tt>--server.endpoint</tt>, <tt>--server.username</tt> and <tt>--server.password</tt> for this. If you do not specify a password, arangosh will prompt for one.     > ./arangosh --server.endpoint tcp://127.0.0.1:8529 --server.username root


<a name="1FirstStepsArangoDBQuerying"></a>

### Querying For Documents 

All documents are stored in collections. All collections are stored in a database. The database object is accessible there the variable <tt>db</tt> from the module     arangosh> db = require("org/arangodb").db;
    [object ArangoDatabase]


Creating a collection is simple. You can use the <tt>_create</tt> method of the <tt>db</tt> variable.     arangosh> db._create("example");
    [ArangoCollection 70628, "example" (status loaded)]


After the collection has been create you can easily access it using the path <tt>db.example</tt>. The collection currently shows as <tt>loaded</tt>, meaning that its loaded into memory. If you restart the server and access the collection again, it will now show as <tt>unloaded</tt>. You can also manually unload a collection     arangosh> db.example.unload();
    arangosh> db.example;
    [ArangoCollection 70628, "example" (status unloaded)]


Whenever you use a collection, ArangoDB will automatically load it into memory for you.

In order to create new documents in a collection, use the <tt>save</tt> operator.     arangosh> db.example.save({ Hallo : "World" });
    { error : false, _id : "70628/1512420", _rev : 1512420 }
    arangosh> db.example.save({ name : "Mustermann", age : 29 });
    { error : false, _id : "70628/1774564", _rev : 1774564 }
    arangosh> db.example.save({ name : "Musterfrau", age : 31 });
    { error : false, _id : "70628/1774565", _rev : 1774565 }


Just storing documents would be no fun. We now want to select some of the stored documents again. In order to select all elements of a collection, one can use the <tt>all</tt> operator. Because this might return a lot of data, we switch on pretty printing before.     arangosh> start_pretty_print();
    use pretty printing


The command <tt>stop_pretty_print</tt> will switch off pretty printing again. Now extract all elements.     arangosh> db.example.all().toArray()
    [
      { 
        _id : "4538791/6308263", 
        _rev : 6308263, 
        age : 31, 
        name : "Musterfrau"
       }, 
      { 
        _id : "4538791/6242727", 
        _rev : 6242727, 
        age : 29, 
        name : "Mustermann"
       }, 
      { 
        _id : "4538791/5980583", 
        _rev : 5980583, 
        Hallo : "World"
       }
    ]


The last document was a mistake, so let's delete it     arangosh> db.example.remove("4538791/5980583")
    true
    arangosh> db.example.all().toArray()
    [
      { 
        _id : "4538791/6308263", 
        _rev : 6308263, 
        age : 31, 
        name : "Musterfrau"
       }, 
      { 
        _id : "4538791/6242727", 
        _rev : 6242727, 
        age : 29, 
        name : "Mustermann"
       }
    ]


Now we want to look for a person with a given name, we can use <tt>by-example</tt> for this. The methods returns a list of documents matching a given example.     arangosh> db.example.byExample({ name: "Musterfrau" }).toArray()
    [
      { 
        _id : "4538791/6308263", 
        _rev : 6308263, 
        age : 31, 
        name : "Musterfrau"
       }
    ]


While the <tt>byExample</tt> works very well for simple queries where you <tt>and</tt> conditions together, the above syntax becomes messy for joins and <tt>or</tt> conditions. Therefore, ArangoDB also supports a full-blown query language.     arangosh> db._query('FOR user IN example FILTER user.name == "Musterfrau" return user').toArray()
    [
      { 
        _id : "4538791/6308263", 
        _rev : 6308263, 
        age : 31, 
        name : "Musterfrau"
       }
    ]


Search for all persons over 30.     arangosh> db._query('FOR user IN example FILTER user.age > 30" return user').toArray()
    [
      { 
        _id : "4538791/6308263", 
        _rev : 6308263, 
        age : 31, 
        name : "Musterfrau"
       }
    ]


You can learn all about the query language <a href="Aql">here</a>. Note that <tt>_query</tt> is a short-cut for <tt>_createStatement</tt> and <tt>execute</tt>. We will come back to these functions when we talk about cursors. 


