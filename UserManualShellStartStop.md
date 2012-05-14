# Starting the ArangoDB Shell

After starting the ArangoDB server, you can access the server using the avocsh JavaScript shell.

<hr>

 <ol><li><a href="UserManualShellStartStop#wiki-1UserManualShellStartStopShell">avocsh</a>  </li><li><a href="UserManualShellStartStop#wiki-1UserManualShellStartStopOptions">Command-Line Options</a>  </li></ol>



 <hr>



<a name="1UserManualShellStartStopShell"></a>

## avocsh

After the server has been <a href="UserManualServerBasics#wiki-1UserManualServerStartStop">started</a>, you can use the ArangoDB shell to administrate the server. Without any arguments, the ArangoDB shell will try to contact the server on port 8529 on the localhost.

    > ./avocsh 
                                _         
       __ ___   _____   ___ ___| |__      
      / _` \ \ / / _ \ / __/ __| '_ \   
     | (_| |\ V / (_) | (__\__ \ | | | 
      \__,_| \_/ \___/ \___|___/_| |_|   
    
    Welcome to avocsh x.y.z. Copyright (c) 2012 triAGENS GmbH.
    Using Google V8 3.8.5 JavaScript engine.
    Using READLINE 6.1.
    
    Connected to Arango DB 127.0.0.1:8529 Version 0.x.y
    
    ------------------------------------- Help -------------------------------------
    Predefined objects:                                                 
      arango:                               ArangoConnection          
      db:                                    ArangoDatabase            
    Example:                                                            
     > db._collections();                    list all collections       
     > db.&lt;coll_name>.all();                 list all documents         
     > id = db.&lt;coll_name>.save({ ... });    save a document            
     > db.&lt;coll_name>.delete(&lt;_id>);         delete a document          
     > db.&lt;coll_name>.document(&lt;_id>);       get a document             
     > help                                  show help pages            
     > helpQueries                           query help                 
     > exit                                                             


The shell will print its own version number and, if successfully connected to a server, the version number of the ArangoDB server.

<a name="1UserManualShellStartStopOptions"></a>

## Command-Line Options

Use <tt>--help</tt> to get a list of command-line options:

    > ./avocsh --help
    STANDARD options:
      --help                  help message
      --log.level &lt;string>    log level (default: "info")
      --no-auto-complete      disable auto completion
      --no-colors             deactivate color support
      --pager &lt;string>        output pager (default: 'more') (default: "more")
      --pretty-print          pretty print values
      --server &lt;string>       server address and port (default: "127.0.0.1:8529")
      --startup &lt;string>      startup path containing the JavaScript files
      --use-pager             use pager
 


