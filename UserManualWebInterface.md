# ArangoDB's Web-Interface

<a href="UserManualArangosh.html">prev</a> | <a href="UserManual.html">home</a> | <a href="HandlingCollections.html">next</a>


<ul><li><a href="UserManualWebInterface">ArangoDB's Web-Interface</a>
<ul><li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceCollections">Collections Tab </a></li>
<li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceQuery">Query Tab </a></li>
<li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceShell">Shell Tab </a></li>
<li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceLogs">Logs Tab </a></li>
<li><a href="UserManualWebInterface#wiki-1UserManualWebInterfaceStatistics">Statistics Tab </a> </li>
</ul>
</li>
</ul>


 

<a name="1UserManualWebInterfaceAccess"></a>

## Accessing the Web-Interface 

The web interfaced can be access as 

    http://localhost:8529


assuming you are using the standard port and no user routings. If you have any application installed, the home page might point to that application instead. In this case use

<a href="http://localhost:8529/_admin/html/index.html">http://localhost:8529/_admin/html/index.html</a>

<a name="1UserManualWebInterfaceCollections"></a>

### Collections Tab 

The collection tabs shows an overview about the loaded and unloaded collections of the database.

 

You can load, unloaded, delete, or inspect the collections. Please note that you should not delete or change system collections, i. e., collections starting with an underscore.

If you click on the magnifying glass, you will get a list of all documents in the collection.

 

Using the pencil you can edit the document.

<a name="1UserManualWebInterfaceQuery"></a>

### Query Tab 

The query tabs allows you to execute AQL queries.

 

Type in a query and execute it.

<a name="1UserManualWebInterfaceShell"></a>

### Shell Tab 

The shell tabs give you access to a JavaScript shell connection to the database server.

 

Use the OK button or return to execute a command.

<a name="1UserManualWebInterfaceLogs"></a>

### Logs Tab 

You can browse the log files.

 

Note that the server only keeps a limited number of log entries. For real log analyses write the logs to disk using syslog or a similar mechanism.

<a name="1UserManualWebInterfaceStatistics"></a>

### Statistics Tab 

Use the statistics tab to display information about the server.

 

Initially no statistics will be display. You must use the add button to configure what type of information should be displayed. 


