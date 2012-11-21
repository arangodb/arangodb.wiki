# About ArangoDB

<ul><li><a href="UserManualBasics">About ArangoDB</a> <ul><li>UserManualServerStartStop <ul><li>UserManualServerStartStopOptions </li></ul>
</li><li><a href="UserManualBasics#wiki-1UserManualServerFE">ArangoDB's Front-End</a> </li><li><a href="UserManualBasics#wiki-1UserManualShellStartStop">Starting the ArangoDB Shell</a> <ul><li><a href="UserManualBasics#wiki-1UserManualShellStartStopOptions">Command-Line Options</a> </li></ul>
</li><li><a href="UserManualBasics#wiki-1UserManualServerStartStopDebug">Starting the ArangoDB Emergency Console</a>  </li></ul>
</li></ul>


  

<a name="1UserManualServerFE"></a>

## ArangoDB's Front-End

The ArangoDB server has a graphical front-end, which allows you to inspect the current state of the server from within your browser. You can use the front-end using the following URL:

<tt>[http://localhost:8529/_admin](http://localhost:8529/_admin)</tt>

Unless you have loaded an application into the ArangoDB server, which remaps the paths, the front-end will also be available under

<tt>[http://localhost:8529/](http://localhost:8529/)</tt>.

The front-end allows you to browse through the collections and documents. If you need to administrate the database, please use the ArangoDB shell described in the next section.

<a name="1UserManualShellStartStop"></a>

## Starting the ArangoDB Shell

After the server has been started, you can use the ArangoDB shell (arangosh) to administrate the server. Without any arguments, the ArangoDB shell will try to contact the server on port 8529 on the localhost. For more information see <a href="UserManualArangosh">The Arango Shell</a>.

    > ./arangosh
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


You might need to set additional options (endpoint, username, and password) when connecting:

    > ./arangosh --server.endpoint tcp://127.0.0.1:8529 --server.username root


The shell will print its own version number and, if successfully connected to a server, the version number of the ArangoDB server.

<a name="1UserManualShellStartStopOptions"></a>

### Command-Line Options

Use <tt>--help</tt> to get a list of command-line options:

    > ./arangosh --help
    STANDARD options:
      --help                                     help message
      --javascript.modules-path <string>         one or more directories separated by cola (default: "bin/../js/client/modules;bin/../js/common/modules")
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
      --use-pager                                use pager


<a name="1UserManualServerStartStopDebug"></a>

## Starting the ArangoDB Emergency Console

The following command starts a emergency console. See below for a list of frequently used options, see <a href="CommandLine">here</a> for a complete list.

Never start the emergency console for a database which also has a server attached to it. In general the ArangoDB shell is what you want.


    > ./arangod --console --log error /tmp/vocbase
    ArangoDB shell [V8 version 3.9.4, DB version 1.x.y]
    
    arango> 1 + 2;
    3
    
    arango> db.geo.count();
    703
 


