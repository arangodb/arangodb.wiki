# Command-Line Options for the ArangoDB

<hr>

 <ul><li><a href="CommandLineArango#wiki-1CommandLineArangoHttpPort">server.http-port</a> </li><li><a href="CommandLineArango#wiki-1CommandLineArangoAdminPort">server.admin-port</a> </li><li><a href="CommandLineArango#wiki-1CommandLineArangoDirectory">database.directory</a> </li><li><a href="CommandLineArango#wiki-1CommandLineArangoMaximalJournalSize">database.maximal-journal-size</a> </li><li><a href="CommandLineArango#wiki-1CommandLineArangoRemoveOnDrop">database.remove-on-drop</a> </li></ul>



 <hr>



<a name="1CommandLineArangoHttpPort"></a>
<b>--server.http-port <em>port</em></b>

Specifies the <em>port</em> for HTTP requests by clients. This will bind to any address available. If you do not specify an admin port, then the http port will serve both client and administration request. If you have higher security requirements, you can use a special administration port.

<b>--server.http-port <em>address</em>:<em>port</em></b>

Specifies the <em>port</em> for HTTP requests by clients. This will bind to the given <em>address</em>, which can be a numeric value like <tt>192.168.1.1</tt> or a name.

<b>--port <em>port</em></b>

This variant can be used as command line option. 


 <hr>



<a name="1CommandLineArangoAdminPort"></a>
<b>--server.admin-port <em>port</em></b>

Specifies the <em>port</em> for HTTP requests by the administrator. This will bind to any address available.

<b>--server.admin-port <em>address</em>:<em>port</em></b>

Specifies the <em>port</em> for HTTP requests by the administrator. This will bind to the given <em>address</em>, which can be a numeric value like 192.168.1.1 or a name. 


 <hr>



<a name="1CommandLineArangoDirectory"></a>
<b>--database.directory <em>directory</em></b>

The directory containing the collections and data-files. Defaults to <tt>/var/lib/arango</tt>.

<b><em>directory</em></b>

When using the command line version, you can simply supply the database directory as argument.

<b>Examples</b>



    > ./arangod /tmp/vocbase
    2012-05-13T12:37:08Z [8145] INFO no user init file '/home/fceller/.arango/arango.conf' found
    2012-05-13T12:37:08Z [8145] INFO using built-in JavaScript startup files
    2012-05-13T12:37:08Z [8145] INFO ArangoDB (version 0.5.0) is ready for business
    2012-05-13T12:37:08Z [8145] INFO HTTP client/admin port: 127.0.0.1:8529
    2012-05-13T12:37:08Z [8145] INFO Have Fun!
 


 <hr>



<a name="1CommandLineArangoMaximalJournalSize"></a>
<b>--database.maximal-journal-size <em>size</em></b>

Maximal size of journal in bytes. Can be overwritten when creating a new collection. Note that this also limits the maximal size of a single document.

The default is <tt>32MB</tt>. 


 <hr>



<a name="1CommandLineArangoRemoveOnDrop"></a>
<b>--database.remove-on-drop <em>flag</em></b>

If <tt>true</tt> and you drop a collection, then they directory and all associated datafiles will be removed from disk. If <tt>false</tt>, then they collection directory will be renamed to <tt>deleted-...</tt>, but remains on hard disk. To restore such a dropped collection, you can rename the directory back to <tt>collection-...</tt>, but you must also edit the file <tt>parameter.json</tt> inside the directory.

The default is <tt>true</tt>. 


 


