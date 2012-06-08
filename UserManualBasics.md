# About ArangoDB

We recently started a new open source project - a universal nosql database called AvocadoDB which became ArangoDB in May 2012.

Key features include:

<ul><li>Schema-free schemata let you combine the space efficiency of MySQL with the performance power of NoSQL </li><li>Use ArangoDB as an application server and fuse your application and database together for maximal throughput </li><li>JavaScript for all: no language zoo, you can use one language from your browser to your back-end </li><li>ArangoDB is multi-threaded - exploit the power of all your cores </li><li>Flexible data modeling: model your data as combination of key-value pairs, documents or graphs - perfect for social relations </li><li>Free index choice: use the correct index for your problem, be it a skip list or a n-gram search </li><li>Configurable durability: let the application decide if it needs more durability or more performance </li><li>No-nonsense storage: ArangoDB uses all of the power of modern storage hardware, like SSD and large caches </li><li>It is open source (Apache Licence 2.0) </li></ul>


For more in-depth information

<ul><li>read more on the [design goals of ArangoDB](http://www.arangodb.org/2012/03/07/avocadodbs-design-objectives) </li><li>[watch the video](http://vimeo.com/36411892) - Martin Schoenert, architect of ArangoDB, gives an introduction of what the ArangoDB project is about. </li><li>or give it a <a href="InstallManual">try</a>. </li></ul>


The ArangoDB database groups documents into collections. Collections and documents can be accessed using queries. For simple queries involving just one collection and one search criteria, you can use a simple interface from within JavaScript code or other languages supported by an API. This interface allows you to select documents from one collection based on just one search criteria. For more complex queries, you can use the Arango Query Language (AQL), which is an evolution of SQL resp. UNQL for the NoSQL world. AQL allows you to use more then one collection, similar to joins from SQL, while still retaining the document and list structures like UNQL.

The ArangoDB database packages comes with various programs:

<ul><li><tt>arangod</tt>: The ArangoDB database daemon. This server program is intended to run as daemon process and to server the various clients connection to the server via TCP / HTTP. See <a href="UserManualBasics#wiki-1UserManualServerStartStop">Starting the ArangoDB Server</a>.</li><li><tt>arangosh</tt>: The ArangoDB shell. A client that implements a read-eval-print loop (REPL) and provides functions to access and administrate the ArangoDB server. See <a href="UserManualBasics#wiki-1UserManualShellStartStop">Starting the ArangoDB Shell</a>.</li><li><tt>arangoimp</tt>: A bulk importer for the ArangoDB server. See <a href="ImpManual">ArangoDB Importer Manual</a></li></ul>


<hr>

<ul><li><a href="UserManualBasics">About ArangoDB</a> <ul><li><a href="UserManualBasics#wiki-1UserManualServerStartStop">Starting the ArangoDB Server</a> <ul><li><a href="UserManualBasics#wiki-1UserManualServerStartStopOptions">Frequently Used Options</a> </li></ul>
</li><li><a href="UserManualBasics#wiki-1UserManualServerFE">ArangoDB's Front-End</a> </li><li><a href="UserManualBasics#wiki-1UserManualShellStartStop">Starting the ArangoDB Shell</a> <ul><li><a href="UserManualBasics#wiki-1UserManualShellStartStopOptions">Command-Line Options</a> </li></ul>
</li><li><a href="UserManualBasics#wiki-1UserManualServerStartStopDebug">Starting the ArangoDB Emergency Console</a>  </li></ul>
</li></ul>



<hr>

 

<a name="1UserManualServerStartStop"></a>

## Starting the ArangoDB Server

The ArangoDB database server has two modes of operation: as server, where it will answer to client requests and an emergency console, in which you can access the database directly. The latter - as the name suggests - should only be used in case of an emergency, for example, a corrupted collection. Using the emergency console allows you to issue all commands normally available in actions and transactions.

You should never start more than one server for the same database, independent from the mode of operation.

The following command starts the ArangoDB database in server mode. You will be able to access the server using HTTP requests on port 8529. See <a href="UserManualBasics#wiki-1UserManualServerStartStopOptions">below</a> for a list of frequently used options, see <a href="CommandLine">here</a> for a complete list.

    > ./arangod /tmp/vocbase
    2012-05-13T12:37:08Z [8145] INFO no user init file '/home/fceller/.arango/arango.conf' found
    2012-05-13T12:37:08Z [8145] INFO using built-in JavaScript startup files
    2012-05-13T12:37:08Z [8145] INFO ArangoDB (version 0.5.0) is ready for business
    2012-05-13T12:37:08Z [8145] INFO HTTP client/admin port: 127.0.0.1:8529
    2012-05-13T12:37:08Z [8145] INFO Have Fun!
 

After starting the server, point your favorite browser to:

<tt>[http://localhost:8529/](http://localhost:8529/)</tt>

to access the administration front-end.

<a name="1UserManualServerStartStopOptions"></a>

### Frequently Used Options

The following command-line options are frequently used. For a full list of options see <a href="CommandLine">here</a>.

<hr>

<tt>&lt;b><em>database-directory</em></b></tt><hr>



Uses the <em>database-directory</em> as base directory. There is an alternative version available for use in configuration files, see <a href="CommandLine#wiki-1CommandLineArango">here</a>.

<hr>

<tt>&lt;b>--help</b></tt><hr>

 <hr>

<tt>&lt;b>-h</b></tt><hr>

 Prints a list of the most common options available and then exits. In order to see all options use <tt>--help-all</tt>. 




<hr>

<tt>&lt;b>--log <em>level</em></b></tt><hr>



Allows the user to choose the level of information which is logged by the server. The <em>level</em> is specified as a string and can be one of the following values: fatal, error, warning, info, debug, trace. For more information see <a href="CommandLineLogging">here</a>.

<hr>

<tt>&lt;b>--server.http-port <em>port</em></b></tt><hr>

 Specifies the <em>port</em> for HTTP requests by clients. This will bind to any address available. If you do not specify an admin port, then the http port will serve both client and administration request. If you have higher security requirements, you can use a special administration port.

<hr>

<tt>&lt;b>--server.http-port <em>address</em>:<em>port</em></b></tt><hr>

 Specifies the <em>address</em> and <em>port</em> for HTTP requests by clients. This will bind to the given <em>address</em>, which can be a numeric value like <tt>192.168.1.1</tt> or a name.

<hr>

<tt>&lt;b>--port <em>port</em></b></tt><hr>

 This variant can be used as command line option. 




<hr>

<tt>&lt;b>--daemon</b></tt><hr>



Runs the server as a daemon (as a background process).

<a name="1UserManualServerFE"></a>

## ArangoDB's Front-End

The ArangoDB server has a graphical front-end, which allows you to inspect the current state of the server. You can read the front-end using the following URL:

<tt>[http://localhost:8529/_admin](http://localhost:8529/_admin)</tt>

Unless you have loaded an application into the ArangoDB server, which remaps the paths, the front-end will also be available under

<tt>[http://localhost:8529/](http://localhost:8529/)</tt>.

 

The front-end allows you the browser through the collections and documents. If you need to administrate the database, please use the ArgangoDB shell described in the next section.

<a name="1UserManualShellStartStop"></a>

## Starting the ArangoDB Shell

After the server has been <a href="UserManualBasics#wiki-1UserManualServerStartStop">started</a>, you can use the ArangoDB shell to administrate the server. Without any arguments, the ArangoDB shell will try to contact the server on port 8529 on the localhost.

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
 

The shell will print its own version number and, if successfully connected to a server, the version number of the ArangoDB server.

<a name="1UserManualShellStartStopOptions"></a>

### Command-Line Options

Use <tt>--help</tt> to get a list of command-line options:

    > ./arangosh --help
    STANDARD options:
      --help                             help message
      --log.level <string>               log level (default: "info")
      --max-upload-size <uint64>         maximum size of import chunks (default: 500000)
      --no-auto-complete                 disable auto completion
      --no-colors                        deactivate color support
      --pager <string>                   output pager (default: "less -X -R -F -L")
      --pretty-print                     pretty print values
      --server <string>                  server address and port (default: "127.0.0.1:8529")
      --startup.directory <string>       startup paths containing the JavaScript files; multiple directories can be 
                                         separated by cola
      --startup.modules-path <string>    one or more directories separated by cola (default: 
                                         "./js/client/modules;./js/common/modules")
      --unit-tests <string>              do not start as shell, run unit tests instead
      --use-pager                        use pager
 

<a name="1UserManualServerStartStopDebug"></a>

## Starting the ArangoDB Emergency Console

The following command starts a emergency console. See below for a list of frequently used options, see <a href="CommandLine">here</a> for a complete list.

Never start the emergency console for a database which also has a server attached to it. In general the ArangoDB shell is what you want.


    > ./arangod --console --log error /tmp/vocbase
    ArangoDB shell [V8 version 3.9.4, DB version 0.5.0]
    
    arango> 1 + 2;
    3
    
    arango> db.geo.count();
    703
  


