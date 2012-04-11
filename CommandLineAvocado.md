# Command-Line Options for the AvocadoDB

<hr>

 <ol><li>database.directory </li><li>database.remove-on-drop </li><li>database.maximal-journal-size </li><li>server.admin-port </li><li>server.http-port </li></ol>



 <hr>



<b>--database.directory <em>directory</em></b>

The directory containing the collections and data-files. Defaults to <tt>/var/lib/avocado</tt>.

<b><em>directory</em></b>

When using the command line version, you can simply supply the database directory as argument.

    > ./avocado --port 8529 /tmp/vocbase
    2011-12-05T09:58:31Z  [2690] INFO AvocadoDB (version 1 (9711)) is ready for business
    2011-12-05T09:58:31Z  [2690] INFO HTTP client port: 8529
    2011-12-05T09:58:31Z  [2690] INFO HTTP admin port: localhost:8530
    2011-12-05T09:58:31Z  [2690] INFO Have Fun!
 




<b>--database.remove-on-drop <em>flag</em></b>

If <tt>true</tt> and you drop a collection, then they directory and all associated datafiles will be removed from disk. If <tt>false</tt>, then they collection directory will be renamed to <tt>deleted-...</tt>, but remains on hard disk. To restore such a dropped collection, you can simple rename to the directory to <tt>collection-...</tt>.

The default is <tt>true</tt>. 




<b>--database.maximal-journal-size <em>size</em></b>

Maximal size of journal in bytes. Can be overwritten when creating a new collection. Note that this also limits the maximal size of a single document.

The default is <tt>32MB</tt>. 




<b>--server.admin-port <em>port</em></b>

Specifies the <em>port</em> for HTTP requests by the administrator. This will bind to any address available.

<b>--server.admin-port <em>address</em>:<em>port</em></b>

Specifies the <em>port</em> for HTTP requests by the administrator. This will bind to the given <em>address</em>, which can be a numeric value like 192.168.1.1 or a name. 




<b>--server.http-port <em>port</em></b>

Specifies the <em>port</em> for HTTP requests by clients. This will bind to any address available. If you do not specify an admin port, then the http port will serve both client and administration request. If you have higher security requirements, you can use a special administration port.

<b>--server.http-port <em>address</em>:<em>port</em></b>

Specifies the <em>port</em> for HTTP requests by clients. This will bind to the given <em>address</em>, which can be a numeric value like <tt>192.168.1.1</tt> or a name.

<b>--port <em>port</em></b>

This variant can be used as command line option. 


 


