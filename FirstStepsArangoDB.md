# First Steps with ArangoDB

 <ul><li><a href="FirstStepsArangoDB">First Steps with ArangoDB</a><ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBIntro">What is ArangoDB? </a></li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBServerStart">Getting Familiar with ArangoDB </a></li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBFirstSteps">Exploring Collections and Documents </a><ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBConnecting">Starting the JavaScript shell </a></li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBTroubleShooting">Troubleshooting </a></li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBQuerying">Querying For Documents </a></li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsArangoDBFE">ArangoDB's Front-End </a></li></ul>
</li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsServerStartStop">Details about the ArangoDB Server </a><ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsServerStartStopOptions">Frequently Used Options </a></li></ul>
</li><li><a href="FirstStepsArangoDB#wiki-1FirstStepsShellStartStop">Details about the ArangoDB Shell </a><ul><li><a href="FirstStepsArangoDB#wiki-1FirstStepsShellStartStopOptions">Command-Line Options </a> </li></ul>
</li></ul>
</li></ul>


  

<a name="1FirstStepsArangoDBIntro"></a>

## What is ArangoDB? 

ArangoDB is a universal open-source database with a flexible data model for documents, graphs, and key-values. You can easily build high performance applications using a convenient sql-like query language or JavaScript/Ruby extensions.

The database server <em>arangod</em> stores all documents and serves them using a REST interface. There are driver for all major language like Ruby, Python, PHP, JavaScript, and Perl. In the following sections we will use the JavaScript shell to communicate with the database and demonstrate some of ArangoDB's features using JavaScript.

Key features include:

<ul><li><em>Schema-free schemata</em> let you combine the space efficiency of MySQL with the performance power of NoSQL</li><li>Use ArangoDB as an <em>application server</em> and fuse your application and database together for maximal throughput</li><li><em>JavaScript for all:</em> no language zoo, you can use one language from your browser to your back-end</li><li><em>Flexible data modeling:</em> model your data as combination of key-value pairs, documents or graphs - perfect for social relations</li><li><em>Free index choice:</em> use the correct index for your problem, be it a skip list or a n-gram search</li><li><em>Configurable durability:</em> let the application decide if it needs more durability or more performance</li><li><em>No-nonsense storage:</em> ArangoDB uses all of the power of modern storage hardware, like SSD and large caches</li><li>It is open source (<em>Apache Licence 2.0</em>)</li></ul>


For more in-depth information

<ul><li>read more on the [design goals](http://www.arangodb.org/2012/03/07/avocadodbs-design-objectives) of ArangoDB</li><li>[watch the video](http://vimeo.com/36411892) - Martin Schoenert, architect of ArangoDB, gives an introduction of what the ArangoDB project is about</li><li>or give it a [try](http://www.arangodb.org/try).</li></ul>


<a name="1FirstStepsArangoDBServerStart"></a>

## Getting Familiar with ArangoDB 

First of all download and install the corresponding RPM or Debian package or use homebrew on the MacOS X. See the [installation manual](InstallManual.html) for more details. In case you just want to experiment with ArangoDB you can use the [on-line](http://www.arangodb.org/try) demo without installing ArangoDB locally.

For Linux:

<ul><li>visit the official ArangoDB download page at [http://www.arangodb.org/download](http://www.arangodb.org/download) and download the correct package for you Linux distribution</li><li>install the package using your favorite package manager</li><li>start up the database server, normally this is done by executing <tt>/etc/init.d/arangod start</tt>. The exact command depends on your Linux distribution</li></ul>


For MacOS X:

<ul><li>execute <tt>brew install arangodb</tt></li><li>and start the server using <tt>/usr/local/sbin/arangod &</tt></li></ul>


After these steps there should be a running instance of <em>arangod</em> - the ArangoDB database server.     unix> ps auxw | fgrep arangod
    arangodb 14536 0.1 0.6 5307264 23464 s002 S 1:21pm 0:00.18 /usr/local/sbin/arangod


If there is no such process, check the log file <tt>/var/log/arangodb/arangod.log</tt> for errors. If you see a log message like 2012-12-03T11:35:29Z [12882] ERROR Database directory version (1) is lower than server version (1.2). 2012-12-03T11:35:29Z [12882] ERROR It seems like you have upgraded the ArangoDB binary. If this is what you wanted to do, please restart with the --upgrade option to upgrade the data in the database directory. 2012-12-03T11:35:29Z [12882] FATAL Database version check failed. Please start the server with the --upgrade option

make sure to start the server once with the <tt>--upgrade</tt> option.

<a name="1FirstStepsArangoDBBinaries"></a>

## ArangoDB programs 

The ArangoDB database package comes with the following programs:

<ul><li><em>arangod</em>: The ArangoDB database daemon. This server program is intended to run as daemon process and to server the various clients connection to the server via TCP / HTTP. See <a href="FirstStepsArangoDB#wiki-1FirstStepsServerStartStop">Details about the ArangoDB Server </a>.</li><li><em>arangosh</em>: The ArangoDB shell. A client that implements a read-eval-print loop (REPL) and provides functions to access and administrate the ArangoDB server. See <a href="FirstStepsArangoDB#wiki-1FirstStepsShellStartStop">Details about the ArangoDB Shell </a>.</li><li><em>arangoimp</em>: A bulk importer for the ArangoDB server. See <a href="ImpManual">ArangoDB's Importer Manual (1.1.0)</a></li></ul>


<a name="1FirstStepsArangoDBBinaries"></a>

## ArangoDB programs 

The ArangoDB database package comes with the following programs:

<ul><li><em>arangod</em>: The ArangoDB database daemon. This server program is intended to run as daemon process and to server the various clients connection to the server via TCP / HTTP. See <a href="FirstStepsArangoDB#wiki-1FirstStepsServerStartStop">Details about the ArangoDB Server </a>.</li><li><em>arangosh</em>: The ArangoDB shell. A client that implements a read-eval-print loop (REPL) and provides functions to access and administrate the ArangoDB server. See <a href="FirstStepsArangoDB#wiki-1FirstStepsShellStartStop">Details about the ArangoDB Shell </a>.</li><li><em>arangoimp</em>: A bulk importer for the ArangoDB server. See <a href="ImpManual">ArangoDB's Importer Manual (1.1.0)</a></li></ul>


<a name="1FirstStepsArangoDBFirstSteps"></a>

## Exploring Collections and Documents 

ArangoDB is a database that serves documents to clients.

<ul><li>A <em>document</em> contains zero or more attributes, each of these attribute has a value. A value can either be a atomic type, i. e., integer, strings, boolean or a list or an embedded document. Documents are normally represented as JSON objects.</li><li>Documents are grouped into <em>collections</em>. A collection can contains zero or more documents.</li><li><em>Queries</em> are used to extract documents based on filtere criterias; queries can be as simple as a query by-example or as complex as a joins using many collections or graph structures.</li><li><em>Cursors</em> are used to iterate over the result of a query.</li><li><em>Indexes</em> are used to speed up of searches; there are various different types of indexes like hash indexes, geo-indexes, bit-indexes.</li></ul>


If you are familiar with RDBMS then it is safe to compare collections to tables and documents to rows. However, bringing structure to the "rows" has many advantages - as you will see later.

<a name="1FirstStepsArangoDBConnecting"></a>

### Starting the JavaScript shell 

The easiest way to connect to the database is the JavaScript shell <em>arangosh</em>. You can either start it from the command-line or as an embedded version in the browser. Using the command-line tool has the advantage that you can use auto-completion.     unix> arangosh --server.password ""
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

The standard setup does not require a password. Depending on you setup, you might need to specify the endpoint, username and password in order to run the shell on your system. You can use the options <tt>--server.endpoint</tt>, <tt>--server.username</tt> and <tt>--server.password</tt> for this. If you do not specify a password, arangosh will prompt for one.     unix> arangosh --server.endpoint tcp://127.0.0.1:8529 --server.username root


<a name="1FirstStepsArangoDBTroubleShooting"></a>

### Troubleshooting 

If the ArangoDB server does not start or if you cannot connect to it using <tt>arangosh</tt> or other clients, you can try to find the problem cause by executing the following steps. If the server starts up without problems, you can skip this section.

<ul><li>check the server log file: if the server has written a log file, it is good to check its contain because it might contain relevant error context information.</li></ul>


<ul><li>check the configuration: the server looks for a coniguration file named <tt>arangod.conf</tt> on startup. The contents of this file will be used as a base configuration that can optionally be overridden with command-line configuration parameters. You should check the config file for the most relevant parameters, such as:<ul><li><tt>server.endpoint</tt>: what IP address and port to bind to,</li><li><tt>log</tt> parameters: if and where to log</li><li><tt>database.directory</tt>: path the database files are stored in</li><li><tt>javascript.action-directory</tt> and <tt>javascript.modules-path</tt>: where to look for Javascript files</li></ul>
If the configuration reveals something is not configured right, the config file should be adjusted and the server be restarted.</li></ul>


<ul><li>start the server manually and check its output: starting the server might fail even before logging is activated so the server will not produce log output. This can happen if the server is configured to write the logs to a file that the server has no permissions on. In this case, the server cannot log an error to the specified log file, but will write a startup error on stderr instead. Starting the server manually will also allow you to override specific configuration options, e.g. to turn on/off file or screen logging etc.</li></ul>


<ul><li>if the server starts up but does not accept any incoming connections, this might be due to firewall configuration between the server and any client(s). The server by default will listen on TCP port 8529. Please make sure this port is actually accessible by other clients if you plan to use ArangoDB in a network setup.When using hostnames in the configuration or when connecting, please make sure the hostname is actually resolvable. Resolving hostnames might invoke DNS, which can be a source of errors on its own.It is generally good advice to not use DNS when specifying the endpoints and connection addresses. Using IP addresses instead will rule out DNS as a source of errors. Another alternative is to use a hostname specified in the local <tt>/etc/hosts</tt> file, which will then bypass DNS.</li></ul>


<ul><li>test if <tt>curl</tt> can connect: once the server is started, you can quickly verify whether it responds to requests at all. This check allows you to determine whether connection errors are client-specific or not. If at least one client can connect, it is likely that connection problems of other clients are not due to ArangoDB's configuration, but due to client or in-between network configurations.You can test connectivity using a simple command such as:<tt>curl --dump - -X GET [http://127.0.0.1:8529/_api/version](http://127.0.0.1:8529/_api/version) && echo</tt>This should return a response with an <tt>HTTP 200</tt> status code when the server is running. If it does, it also means the server is generally accepting connections. Alternative tools to check connectivity are <tt>lynx</tt> or <tt>ab</tt>.</li></ul>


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


Now we want to look for a person with a given name, we can use <tt>byExample</tt> for this. The methods returns a list of documents matching a given example.     arangosh> db.example.byExample({ name: "Musterfrau" }).toArray()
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

<a name="1FirstStepsArangoDBFE"></a>

### ArangoDB's Front-End 

The ArangoDB server has a graphical front-end, which allows you to inspect the current state of the server from within your browser. You can use the front-end using the following URL:     http://localhost:8529/_admin/html/index.html


Unless you have loaded an application into the ArangoDB server, which remaps the paths, the front-end will also be available under     http://localhost:8529/


The front-end allows you to browse through the collections and documents. If you need to administrate the database, please use the ArangoDB shell described in the next section.

<a name="1FirstStepsServerStartStop"></a>

## Details about the ArangoDB Server 

The ArangoDB database server has two modes of operation: as server, where it will answer to client requests, and an emergency console, in which you can access the database directly. The latter - as the name suggests - should only be used in case of an emergency, for example, a corrupted collection. Using the emergency console allows you to issue all commands normally available in actions and transactions. When starting the server in emergency console mode, the server cannot handle any client requests.

You should never start more than one server using the same database directory, independent from the mode of operation. Normally ArangoDB will prevent you from doing this by placing a lockfile in the database directory and not allowing a second ArangoDB instance to use the same database directory if a lockfile is already present.

The following command starts the ArangoDB database in server mode. You will be able to access the server using HTTP requests on port 8529. See <a href="FirstStepsArangoDB#wiki-1FirstStepsServerStartStopOptions">below</a> for a list of frequently used options, see <a href="CommandLine">here</a> for a complete list.     unix> /usr/local/sbin/arangod /tmp/vocbase
    20ZZ-XX-YYT12:37:08Z [8145] INFO using built-in JavaScript startup files
    20ZZ-XX-YYT12:37:08Z [8145] INFO ArangoDB (version 1.x.y) is ready for business
    20ZZ-XX-YYT12:37:08Z [8145] INFO Have Fun!


After starting the server, point your favorite browser to:     http://localhost:8529/


to access the administration front-end.

To start the server at system boot time, you should use one of the pre-rolled packages that will install the necessary start / stop scripts for ArangoDB. To start and stop the server manually, you can use the start / stop script like this (provided the start / stop script is located in /etc/init.d/arangod, the command actual name and invocation are platform-dependent):     /etc/init.d/arangod start


To stop the server, you can use the command     /etc/init.d/arangod stop


You may require root privileges to execute these commands.

If you compiled ArangoDB from source and did not use any installation package, or you are using non-default locations and/or multiple ArangoDB instances on the same host, you may want to start the server process manually. You can do so by invoking the arangod binary from the command line as shown before. To stop the database server gracefully, you can either pressCTRL-C or by send the SIGINT signal to the server process. On many systems, this can be achieved with the following command:     kill -2 `pidof arangod`


<a name="1FirstStepsServerStartStopOptions"></a>

### Frequently Used Options 

The following command-line options are frequently used. For a full list of options see <a href="CommandLine">here</a>.

 XMLMISSING  XMLMISSING database-directory XMLMISSING  XMLMISSING 

Uses the  XMLMISSING database-directory XMLMISSING  as base directory. There is an alternative version available for use in configuration files, see <a href="CommandLine#wiki-1CommandLineArango">here</a>.

 XMLMISSING --help XMLMISSING 

 XMLMISSING -h XMLMISSING 

Prints a list of the most common options available and then exits. In order to see all options use <tt>--help-all</tt>. 



 XMLMISSING --log  XMLMISSING level XMLMISSING  XMLMISSING 

Allows the user to choose the level of information which is logged by the server. The  XMLMISSING level XMLMISSING  is specified as a string and can be one of the following values: fatal, error, warning, info, debug, trace. For more information see <a href="CommandLine#wiki-1CommandLineLogging">here</a>.

 XMLMISSING --server.endpoint  XMLMISSING endpoint XMLMISSING  XMLMISSING 

Specifies an  XMLMISSING endpoint XMLMISSING  for HTTP requests by clients. Endpoints have the following pattern:<ul><li>tcp://ipv4-address:port - TCP/IP endpoint, using IPv4</li><li>tcp://[ipv6-address]:port - TCP/IP endpoint, using IPv6</li><li>ssl://ipv4-address:port - TCP/IP endpoint, using IPv4, SSL encryption</li><li>ssl://[ipv6-address]:port - TCP/IP endpoint, using IPv6, SSL encryption</li><li>unix:///path/to/socket - Unix domain socket endpoint</li></ul>


If a TCP/IP endpoint is specified without a port number, then the default port (8529) will be used. If multiple endpoints need to be used, the option can be repeated multiple times.



    > ./arangod --server.endpoint tcp://127.0.0.1:8529 --server.endpoint ssl://127.0.0.1:8530 -server.keyfile server.pem /tmp/vocbase
    2012-07-26T07:07:47Z [8161] INFO using SSL protocol version 'TLSv1'
    2012-07-26T07:07:48Z [8161] INFO using endpoint 'ssl://127.0.0.1:8530' for http ssl requests
    2012-07-26T07:07:48Z [8161] INFO using endpoint 'tcp://127.0.0.1:8529' for http tcp requests
    2012-07-26T07:07:49Z [8161] INFO ArangoDB (version 1.1.alpha) is ready for business
    2012-07-26T07:07:49Z [8161] INFO Have Fun!


Note that if you are using SSL-encrypted endpoints, you must also supply the path to a server certificate using the --server.keyfile option. 



 XMLMISSING --server.disable-authentication  XMLMISSING value XMLMISSING  XMLMISSING 

Setting  XMLMISSING value XMLMISSING  to true will turn off authentication on the server side so all clients can execute any action without authorisation and privilege checks.

The default value is <tt>false</tt>. 



 XMLMISSING --server.keep-alive-timeout XMLMISSING 

Allows to specify the timeout for HTTP keep-alive connections. The timeout value must be specified in seconds. Idle keep-alive connections will be closed by the server automatically when the timeout is reached. A keep-alive-timeout value 0 will disable the keep alive feature entirely. 



 XMLMISSING --daemon XMLMISSING 

Runs the server as a daemon (as a background process).

<a name="1FirstStepsShellStartStop"></a>

## Details about the ArangoDB Shell 

After the server has been <a href="FirstStepsArangoDB#wiki-1FirstStepsServerStartStop">started</a>, you can use the ArangoDB shell (arangosh) to administrate the server. Without any arguments, the ArangoDB shell will try to contact the server on port 8529 on the localhost. For more information see <a href="UserManualArangosh">The Arango Shell</a>. You might need to set additional options (endpoint, username, and password) when connecting:     unix> ./arangosh --server.endpoint tcp://127.0.0.1:8529 --server.username root


The shell will print its own version number and, if successfully connected to a server, the version number of the ArangoDB server.

<a name="1FirstStepsShellStartStopOptions"></a>

### Command-Line Options 

Use <tt>--help</tt> to get a list of command-line options:     unix> ./arangosh --help
    STANDARD options:
      --help                                     help message
      --javascript.modules-path <string>         one or more directories separated by cola (default: "...")
      --javascript.startup-directory <string>    startup paths containing the JavaScript files; multiple directories can be separated by cola
      --javascript.unit-tests <string>           do not start as shell, run unit tests instead
      --jslint <string>                          do not start as shell, run jslint instead
      --log.level <string>                       log level (default: "info")
      --max-upload-size <uint64>                 maximum size of import chunks (in bytes) (default: 500000)
      --no-auto-complete                         disable auto completion
      --no-colors                                deactivate color support
      --pager <string>                           output pager (default: "less -X -R -F -L")
      --pretty-print                             pretty print values
      --quiet                                    no banner
      --server.connect-timeout <int64>           connect timeout in seconds (default: 3)
      --server.endpoint <string>                 endpoint to connect to, use 'none' to start without a server (default: "tcp://127.0.0.1:8529")
      --server.password <string>                 password to use when connecting (leave empty for prompt)
      --server.request-timeout <int64>           request timeout in seconds (default: 300)
      --server.username <string>                 username to use when connecting (default: "root")
      --use-pager                                use pager__~3__ 


