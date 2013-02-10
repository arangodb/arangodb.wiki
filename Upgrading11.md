# Upgrading to ArangoDB 1.1

<a href="NewFeatures11.html">prev</a> | <a href="Home.html">home</a> | <a href="UserManual.html">next</a>


<ul><li><a href="Upgrading11#wiki-1Upgrading11Introduction">Upgrading </a>
<ul><li><a href="Upgrading11#wiki-1Upgrading11NewDependencies">New Dependencies </a></li>
<li><a href="Upgrading11#wiki-1Upgrading11VersionCheck">Database Directory Version Check and Upgrade </a></li>
<li><a href="Upgrading11#wiki-1Upgrading11ServerOptions">Server Startup Options Changes </a></li>
<li><a href="Upgrading11#wiki-1Upgrading11StartScripts">Start / Stop Scripts </a></li>
<li><a href="Upgrading11#wiki-1Upgrading11CollectionTypes">Collection Types </a></li>
<li><a href="Upgrading11#wiki-1Upgrading11ShellImport">arangoimp / arangosh </a></li>
<li><a href="Upgrading11#wiki-1Upgrading11Syslog">Change of Syslog Usage </a></li>
</ul>
</li>
<li><a href="Upgrading11#wiki-1Upgrading11Troubleshooting">Troubleshooting </a></li>
<li><a href="Upgrading11#wiki-1Upgrading11RemovedFeatures">Removed Features </a>
<ul><li><a href="Upgrading11#wiki-1Upgrading11RemovedDependencies">Removed Dependencies </a> </li>
</ul>
</li>
</ul>


 

<a name="1Upgrading11Introduction"></a>

## Upgrading 

ArangoDB 1.1 introduces new features but may in some respect have slightly different behavior than in 1.0.

This is unavoidable as new features get introduced and others become superfluous.

The following list contains changes in ArangoDB 1.1 that are not 100% downwards-compatible to ArangoDB 1.0.

Existing users of ArangoDB 1.0 should read the list carefully and make sure they have undertaken all necessary steps and precautions before upgrading from ArangoDB 1.0 to ArangoDB 1.1. Also check <a href="Upgrading11#wiki-1Upgrading11Troubleshooting">Troubleshooting </a>.

<a name="1Upgrading11NewDependencies"></a>

### New Dependencies 

As ArangoDB 1.1 supports SSL connections, ArangoDB can only be built on servers with the OpenSSL library installed. The OpenSSL is not bundled with ArangoDB and must be installed separately.

<a name="1Upgrading11VersionCheck"></a>

### Database Directory Version Check and Upgrade 

Starting with ArangoDB 1.1, <em>arangod</em> will perform a database version check at startup.

It will look for a file named <em>VERSION</em> in its database directory. If the file is not present (it will not be present in an ArangoDB 1.0 database), <em>arangod</em> in version 1.1 will perform an auto-upgrade. This auto-upgrade will create the system collections necessary to run ArangoDB 1.1, and it will also create the VERSION file.

If the <em>VERSION</em> file is present but is from a non-matching version of ArangoDB, <em>arangod</em> will also refuse to start and ask the user to start the server with the option <tt>--upgrade</tt>.

This procedure shall ensure that users in the future will have full control over when they perform any updates/upgrades of their data, and do not risk running an incompatible tandem of server and database.

ArangoDB users are asked to start the server with the <tt>--upgrade</tt> option when upgrading from one version of ArangoDB to a higher version (e.g. from 1.0 to 1.1 in this case), but also after pulling the latest ArangoDB source code while staying in the same minor version (e.g. when updating from 1.1-beta1 to 1.1-beta2).

The upgrade procedure is started when the server is started with the additional command line option <tt>--upgrade</tt> as follows: 

    > bin/arangod --server.endpoint tcp://127.0.0.1:8529 --database.directory /tmp/voctest --upgrade
    
    ...
    2012-12-03T11:22:08Z [11573] INFO Starting upgrade from version 1.0 to 1.1.beta2
    2012-12-03T11:22:08Z [11573] INFO Found 9 defined task(s), 9 task(s) to run
    ...
    2012-12-03T11:22:08Z [11573] INFO Upgrade successfully finished


The upgrade procecure will execute the defined tasks to run <em>arangod</em> with all new features and data formats. It should normally run without problems and indicate success at script end. If it detects a problem that it cannot fix, it will halt on the first error and warn the user.

Re-starting arangod with the <tt>--upgrade</tt> option will execute only the previously failed and not yet executed tasks.

<a name="1Upgrading11ServerOptions"></a>

### Server Startup Options Changes 

### Port options and endpoints




The following startup options have been removed for <em>arangod</em> in version 1.1:


<ul><li><tt>--port</tt></li>
<li><tt>--server.port</tt></li>
<li><tt>--server.http-port</tt></li>
<li><tt>--server.admin-port</tt></li>
</ul>


All these options are replaced by the new <tt>--server.endpoint</tt> option in ArangoDB 1.1.

The server must now be started with a defined endpoint. The new <tt>--server.endpoint</tt> option is required to specify the protocol, hostname and port the server should use when listening for incoming connections.

The <tt>--server.endpoint</tt> option must be specified on server start, either on the command line or via a configuration file, otherwise <em>arangod</em> will refuse to start.

The server can be bound to one or multiple endpoints at once. The following endpoint specification sytnax is currently supported:


<ul><li><tt>tcp://host:port</tt> (HTTP over IPv4)</li>
<li><tt>tcp://[host]:port</tt> (HTTP over IPv6)</li>
<li><tt>ssl://host:port</tt> (HTTP over SSL-encrypted IPv4)</li>
<li><tt>ssl://[host]:port</tt> (HTTP over SSL-encrypted IPv6)</li>
<li><tt>unix:///path/to/socket</tt> (HTTP over UNIX socket)</li>
</ul>


An example value for the option is <tt>--server.endpoint tcp://127.0.0.1:8529</tt>. This will make the server listen to requests coming in on IP address 127.0.0.1 on port 8529, and that use HTTP over TCP/IPv4.

### Authorization




Starting from 1.1, <em>arangod</em> may be started with authentication turned on. When authentication is turned on, all requests incoming to <em>arangod</em> via the HTTP interface must carry an <em>HTTP authorization</em> header with a valid username and password in order to be processed. Clients sending requests without HTTP autorization headers or with invalid usernames/passwords will be rejected by arangod with an HTTP 401 error.

The upgrade procedure for ArangoDB 1.1 will create a default user <em>root</em> with an empty password when run initially.

To turn authorization off, the server can be started with the following command line option: 

    --server.disable-authentication true


Of course this option can also be stored in a configuration file.

### HTTP keep-alive




The following <em>arangod</em> startup options have been removed in ArangoDB 1.1:


<ul><li><tt>--server.require-keep-alive</tt></li>
<li><tt>--server.secure-require-keep-alive</tt></li>
</ul>


In version 1.1, the server will behave as follows automatically which should be more conforming to the HTTP standard:


<ul><li>if a client sends a <tt>Connection: close</tt> HTTP header, the server will close the connection as requested</li>
<li>if a client sends a <tt>Connection: keep-alive</tt> HTTP header, the server will not close the connection but keep it alive as requested</li>
<li>if a client does not send any <tt>Connection</tt> HTTP header, the server will assume <em>keep-alive</em> if the request was an HTTP/1.1 request, and <em>close</em> if the request was an HTTP/1.0 request</li>
<li>dangling keep-alive connections will be closed automatically by the server after a configurable amount of seconds. To adjust the value, use the new server option <tt>--server.keep-alive-timeout</tt>.</li>
<li>Keep-alive can be turned off in ArangoDB by setting <tt>--server.keep-alive-timeout</tt> to a value of <tt>0</tt>.</li>
</ul>


As ArangoDB 1.1 will use keep-alive by default for incoming HTTP/1.1 requests without a <tt>Connection</tt> header, using ArangoDB 1.1 from a browser will likely result in the same connection being re-used. This may be unintuitive because requests from a browser to ArangoDB will effectively be serialised, not parallelised. To conduct parallel requests from a browser, you should either set <tt>--server.keep-alive-timeout</tt> to a value of <tt>0</tt>, or make your browser send <tt>Connection: close</tt> HTTP headers with its requests.

<a name="1Upgrading11StartScripts"></a>

### Start / Stop Scripts 

The user used in start and stop scripts has changed from <em>arango</em> to <em>arangodb</em>. Furthermore, the start script name itself has changed from <em>arangod</em> to <em>arangodb</em>. Additionally, the default database directory name changed from _/var/arangodb_ to _/var/lib/arangodb_. This was necessary to be more compliant with various Linux policies.

<a name="1Upgrading11CollectionTypes"></a>

### Collection Types 

In ArangoDB 1.1, collection types have been introduced:


<ul><li>regular documents go into <em>document</em>-only collections,</li>
<li>and edges go into <em>edge</em> collections.</li>
</ul>


The prefixing (<tt>db.xxx</tt> and <tt>edges.xxx</tt>) that could be used to access a collection thus works slightly differently in 1.1:

<tt>edges.xxx</tt> can still be used to access collections, however, it will not determine the type of existing collections anymore. In 1.0, you could write <tt>edges.xxx.something</tt> and <tt>xxx</tt> was automatically treated as an <em>edge</em> collection.

As collections know and save their type in ArangoDB 1.1, this might work slightly differently. The type of existing collections is immutable and not modifiable by changing the prefix (<tt>db</tt> or <tt>edges</tt>).

In 1.1, <em>edge</em> collections can be created via the following ways:


<ul><li><tt>edges._create()</tt> as in 1.0</li>
<li>addtionally there is a new method <tt>db._createEdgeCollection()</tt></li>
</ul>


To create <em>document</em> collections, the following methods are available:


<ul><li><tt>db._create()</tt> as in 1.0,</li>
<li>additionally there is now <tt>db._createDocumentCollection()</tt></li>
</ul>


Collections in 1.1 are now either <em>document</em>-only or <em>edge</em> collections, but the two concepts cannot be mixed in the same collection.

The upgrade procedure for ArangoDB 1.1 will determine the types of existing collections from 1.0 once, based on the inspection of the first 50 documents in the collection.

If one of the documents contains either a <tt>_from</tt> or a <tt>_to</tt> attribute, the collection is made an <em>edge</em> collection. Otherwise, the collection is marked as a <em>document</em> collection.

This distinction is important because edges can only be created in <em>edge</em> collections starting with 1.1. User code may need to be adjusted to work with ArangoDB 1.1 if it tries to insert edges into <em>document</em>-only collections.

User code must also be adjusted if it uses the <tt>ArangoEdges</tt> or <tt>ArangoEdgesCollection</tt> objects that were present in ArangoDB 1.0 on the server. This only affects user code that was intended to be run on the server, directly in ArangoDB. The <tt>ArangoEdges</tt> or <tt>ArangoEdgesCollection</tt> objects were not exposed to <em>arangosh</em> or any other clients.

<a name="1Upgrading11ShellImport"></a>

### arangoimp / arangosh 

The parameters <tt>--connect-timeout</tt> and <tt>--request-timeout</tt> for <em>arangosh</em> and <em>arangoimp</em> have been renamed to <tt>--server.connect-timeout</tt> and <tt>--server.request-timeout</tt>.

The parameter <tt>--server</tt> has been removed for both <em>arangoimp</em> and <em>arangosh</em>.

To specify a server to connect to, the client tools now provide an option <tt>--server.endpoint</tt>. This option can be used to specify the protocol, hostname and port for the connection. The default endpoint that is used when none is specified is <tt>tcp://127.0.0.1:8529</tt>. For more information on the endpoint specification syntax, see above.

The options <tt>--server.username</tt> and <tt>--server.password</tt> have been added for <em>arangoimp</em> and <em>arangosh</em> in order to use authorization from these client tools, too.

These options can be used to specify the username and password when connecting via client tools to the <em>arangod</em> server. If no password is given on the command line, <em>arangoimp</em> and <em>arangosh</em> will interactively prompt for a password. If no username is specified on the command line, the default user <em>root</em> will be used but there will still be a password prompt.

<a name="1Upgrading11Syslog"></a>

### Change of Syslog Usage 

In 1.0, arangod always logged its output to the syslog, regardless of any other logging that was configured. In 1.1, this has changed. Log messages will be sent to the syslog only if the server is started with the <tt>--log.syslog</tt> option and a non-empty string (the log facility) is given to it. This is in accordance with the 1.0 documentation.

<a name="1Upgrading11Troubleshooting"></a>

## Troubleshooting 

If you cannot find a solution here, please ask the Google-Group at <a href="http://groups.google.com/group/arangodb">http://groups.google.com/group/arangodb</a>

## Problem: ArangoDB does not start after upgrade





<ul><li>Check the logfile <tt>/var/log/arangodb/arangod.log</tt></li>
</ul>



<ul><li>Check the permissions of these directories:
<ul><li><tt>/var/lib/arangodb/</tt></li>
<li><tt>/var/run/arangodb/</tt></li>
<li><tt>/var/log/arangodb/</tt></li>
</ul>
These directories and all files have to be readable and writable for the user "arangodb" and group "arangodb" (not for MacOSX). Double check that the user is "arangodb" not "arango".Change the permissions using: 

    unix> chown -R arangodb:arangodb /var/lib/arangodb/ /var/run/arangodb/ /var/log/arangodb/
</li>
</ul>



<ul><li>Check the configuration file in: 

    /etc/arangodb/arangod.conf
</li>
</ul>


## Problem: Packet manager finds no upgrade





<ul><li>Check the name of the repository here:<a href="http://www.arangodb.org/download">http://www.arangodb.org/download</a></li>
</ul>


## Problem: Database is empty




Check that the database file 

    /var/lib/arangodb


contains your collections. If it is empty, check the old location of the database at 

    /var/arangodb


If necessary, stop the server, copy the files using 

    cp /var/arangodb/* /var/lib/arangodb


and start the server agaib.

<a name="1Upgrading11RemovedFeatures"></a>

## Removed Features 

<a name="1Upgrading11RemovedDependencies"></a>

### Removed Dependencies 

ArangoDB no longer requires BOOST, ZeroMQ, or ProtocolBuffers.

<a name="1Upgrading11RemovedFunctionality"></a>

### Removed Functionality 

### Configuration




In 1.0, there were unfinished REST APIs available at the <tt>/_admin/config</tt> URL suffix. These APIs were stubs only and have been removed in ArangoDB 1.1.

### Front-End User and Session Management




In 1.0, there was an API to manage user and session for the GUI administraion interface. In 1.1 the user management is part of the database (not just the front-end). There the calls to <tt>_admin/user-manager</tt> where removed. 


