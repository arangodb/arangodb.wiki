# New Features in ArangoDB 1.1

 <a href="Upgrading12">prev</a> | <a href="Home">home</a> | <a href="Upgrading11">next</a> 


<ul><li><a href="NewFeatures11#wiki-1NewFeatures11Introduction">Features and Improvements </a>
<ul><li><a href="NewFeatures11#wiki-1NewFeatures11CollectionTypes">Collection Types </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11BatchRequests">Batch Requests </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11PartialUpdates">Support for Partial Updates </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11AqlImprovements">AQL Improvements </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11DiskSynchronisation">Disk Synchronisation Improvements </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11ServerStatistics">Server Statistics </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11Endpoints">Endpoints and SSL support </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11RequestHandling">Improved HTTP Request Handling </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11V8Options">Using V8 Options </a></li>
<li><a href="NewFeatures11#wiki-1NewFeatures11Other">Other Improvements </a> </li>
</ul>
</li>
</ul>


 

<a name="1NewFeatures11Introduction"></a>

## Features and Improvements 

The following list shows in detail which features have been added or improved in ArangoDB 1.1. Additionally, ArangoDB 1.1 contains a lot of bugfixes that are not listed separately.

<a name="1NewFeatures11CollectionTypes"></a>

### Collection Types 

In ArangoDB 1.1, collections are now explicitly typed:


<ul><li>regular documents go into <em>document</em>-only collections,</li>
<li>and edges go into <em>edge</em> collections.</li>
</ul>


In 1.0, collections were untyped, and edges and documents could be mixed in the same collection. Whether or not a collection was to be treated as an <em>edge</em> or <em>document</em> collection was decided at runtime by looking at the prefix used (e.g. <tt>db.xxx</tt> vs. <tt>edges.xxx</tt>).

The explicit collection types used in ArangoDB allow users to query the collection type at runtime and make decisions based on the type: 

    arangosh> db.users.type();


Extra Javascript functions have been introduced to create collections: 

    arangosh> db._createDocumentCollection("users");
    arangosh> db._createEdgeCollection("relationships");


The "traditional" functions are still available: 

    arangosh> db._create("users");
    arangosh> edges._create("relationships");


The ArangoDB web interface also allows the explicit creation of <em>edge</em> collections.

<a name="1NewFeatures11BatchRequests"></a>

### Batch Requests 

ArangoDB 1.1 provides a new REST API for batch requests at <tt>/_api/batch</tt>.

Clients can use the API to send multiple requests to ArangoDB at once. They can package multiple requests into just one aggregated request.

ArangoDB will then unpack the aggregated request and process the contained requests one-by-one. When done it will send an aggregated response to the client, that the client can then unpack to get the list of individual responses.

Using the batch request API may save network overhead because it reduces the number of HTTP requests and responses that clients and ArangoDB need to exchange. This may be especially important if the network is slow or if the individual requests are small and the network overhead per request would be significant.

It should be noted that packing multiple individual requests into one aggregate request on the client side introduces some overhead itself. The same is true for the aggregate request unpacking and assembling on the server side. Using batch requests may still be beneficial in many cases, but it should be obvious that they should be used only when they replace a considerable amount of individual requests.

For more information see <a href="HttpBatch">HTTP Interface for Batch Requests</a> and <a href="http://www.arangodb.org/2012/10/04/gain-factor-of-5-using-batch-updates">this blog article</a>.

<a name="1NewFeatures11PartialUpdates"></a>

### Support for Partial Updates 

The REST API for documents now offers the HTTP PATCH method to partially update documents. A partial update allows specifying only the attributes the change instead of the full document. Internally, it will merge the supplied attributes into the existing document.

Completely overwriting/replacing entire documents is still available via the HTTP PUT method in ArangoDB 1.0. In <em>arangosh</em>, the partial update method is named <em>update</em>, and the previously existing <em>replace</em> method still performs a replacement of the entire document as before.

This call with replace just the <tt>active</tt> attribute of the document <tt>user</tt>. All other attributes will remain unmodified. The document revision number will of course be updated as updating creates a new revision: 

    arangosh> db.users.update(user, { "active" : false });


Contrary, the <tt>replace</tt> method will replace the entire existing document with the data supplied. All other attributes will be removed. Replacing will also create a new revision: 

    arangosh> db.users.replace(user, { "active" : false });


For more information, please check <a href="RestDocument">REST Interface for Documents</a>.

<a name="1NewFeatures11AqlImprovements"></a>

### AQL Improvements 

The following functions have been added or extended in the ArangoDB Query Language (AQL) in ArangoDB 1.1:


<ul><li><tt>MERGE_RECURSIVE()</tt>: new function that merges documents recursively. Especially, it will merge sub-attributes, a functionality not provided by the previously existing <tt>MERGE()</tt> function.</li>
<li><tt>NOT_NULL()</tt>: now works with any number of arguments and returns the first non-null argument. If all arguments are <tt>null</tt>, the function will return <tt>null</tt>, too.</li>
<li><tt>FIRST_LIST()</tt>: new function that returns the first argument that is a list, and <tt>null</tt> if none of the arguments are lists.</li>
<li><tt>FIRST_DOCUMENT()</tt>: new function that returns the first argument that is a document, and <tt>null</tt> if none of the arguments are documents.</li>
<li><tt>TO_LIST()</tt>: converts the argument into a list.</li>
</ul>


<a name="1NewFeatures11DiskSynchronisation"></a>

### Disk Synchronisation Improvements 

### Synchronisation of Shape Data




ArangoDB 1.1 provides an option <tt>--database.force-sync-shapes</tt> that controls whether shape data (information about document attriubte names and attribute value types) should be synchronised to disk directly after each write, or if synchronisation is allowed to happen asynchronously. The latter options allows ArangoDB to return faster from operations that involve new document shapes.

In ArangoDB 1.0, shape information was always synchronised to disk, and users did not have any options. The default value of <tt>--database.force-sync-shapes</tt> in ArangoDB 1.1 is <tt>true</tt> so it is fully compatible with ArangoDB 1.0. However, in ArangoDB 1.1 the direct synchronisation can be turned off by setting the value to <tt>false</tt>. Direct synchronisation of shape data will then be disabled for collections that have a <tt>waitForSync</tt> value of <tt>false</tt>. Shape data will always be synchronised directly for collections that have a <tt>waitForSync</tt> value of <tt>true</tt>.

Still, ArangoDB 1.1 may need to perform less synchronisation when it writes shape data (attribute names and attribute value types of collection documents).

Users may benefit if they save documents with many different structures (in terms of document attribute names and attribute value types) in the same collection. If only small amounts of distinct document shapes are used, the effect will not be noticable.

### Finer Control of Disk Sync Behavior for CRUD operations




ArangoDB stores all document data in memory-mapped files. When adding new documents, updating existing documents or deleting documents, these modifications are appended at the end of the currently used memory-mapped datafile.

It is configurable whether ArangoDB should directly respond then and synchronise the changes to disk asynchronously, or if it should force the synchronisation before responding. The parameter to control this is named <tt>waitForSync</tt> and can be set on a per-collection level.

Often, sychronisation is not required on collection level, but on operation level. ArangoDB 1.1 tries to improve on this by providing extra parameters for the REST and Javascript <em>document</em> and <em>edge</em> modification operations.

This parameter can be used to force synchronisation for operations that work on collections that have <tt>waitForSync</tt> set to <tt>false</tt>.

The following REST API methods support the parameter <tt>waitForSync</tt> to force synchronisation:


<ul><li><tt>POST /_api/document</tt>: adding a document</li>
<li><tt>POST /_api/edge</tt>: adding an edge</li>
<li><tt>PATCH /_api/document</tt>: partially update a document</li>
<li><tt>PATCH /_api/edge</tt>: partially update an edge</li>
<li><tt>PUT /_api/document</tt>: replace a document</li>
<li><tt>PUT /_api/edge</tt>: replace an edge</li>
<li><tt>DELETE /_api/document</tt>: delete a document</li>
<li><tt>DELETE /_api/edge</tt>: delete an edge</li>
</ul>


If the <tt>waitForSync</tt> parameter is omitted or set to <tt>false</tt>, the collection-level synchronisation behavior will be applied. Setting the parameter to <tt>true</tt> will force synchronisation.

The following Javascript methods support forcing synchronisation, too:


<ul><li><tt>save()</tt></li>
<li><tt>update()</tt></li>
<li><tt>relace()</tt></li>
<li><tt>delete()</tt></li>
</ul>


Force synchronisation of a save operation: 

    > db.users.save({"name":"foo"}, true);


If the second parameter is omitted or set to <tt>false</tt>, the collection-level synchronisation behavior will be applied. Setting the parameter to <tt>true</tt> will force synchronisation.

<a name="1NewFeatures11ServerStatistics"></a>

### Server Statistics 

ArangoDB 1.1 allows querying the server status via the administration front-end (see <a href="UserManualWebInterface#wiki-1UserManualWebInterfaceStatistics">Statistics Tab </a>) or via REST API methods.

The following methods are available:
<ul><li><tt>GET /_admin/connection-statistics</tt>: provides connection statistics</li>
<li><tt>GET /_admin/request-statistics</tt>: provides request statistics</li>
</ul>


Both methods return the current figures and historical values. The historical figures are aggregated. They can be used to monitor the current server status as well as to get an overview of how the figures developed over time and look for trends.

The ArangoDB web interface is using these APIs to provide charts with the server connection statistics figures. It has a new tab "Statistics" for this purpose.

For more information on the APIs, please refer to <a href="http://www.arangodb.org/manuals/1.1/HttpSystem.html#HttpSystemConnectionStatistics">HttpSystemConnectionStatistics</a> and <a href="http://www.arangodb.org/manuals/1.1/HttpSystem.html#HttpSystemRequestStatistics">HttpSystemRequestStatistics</a>.

<a name="1NewFeatures11Endpoints"></a>

### Endpoints and SSL support 

ArangoDB can now listen to incoming connections on one or many "endpoint" of different types. In ArangoDB lingo, an endpoint is the combination of a protocol and some configuration for it.

The currently supported protocol types are:


<ul><li><tt>tcp</tt>: for unencrypted connection over TCP/IP</li>
<li><tt>ssl</tt>: for secure connections using SSL over TCP/IP</li>
<li><tt>unix</tt>: for connections over Unix domain sockets</li>
</ul>


You should note that the data transferred inside the protocol is still HTTP, regardless of the chosen protocol. The endpoint protocol can thus be understood as the envelope that all HTTP communication is shipped inside.

To specify an endpoint, ArangoDB 1.1 introduces a new option <tt>--server.endpoint</tt>. The values accepted by this option have the following specification syntax:


<ul><li><tt>tcp://host:port (HTTP over IPv4)</tt></li>
<li><tt>tcp://[host]:port (HTTP over IPv6)</tt></li>
<li><tt>ssl://host:port (HTTP over SSL-encrypted IPv4)</tt></li>
<li><tt>ssl://[host]:port (HTTP over SSL-encrypted IPv6)</tt></li>
<li><tt>unix:///path/to/socket (HTTP over Unix domain socket)</tt></li>
</ul>


### TCP endpoints




The configuration options for the <tt>tcp</tt> endpoint type are hostname/ip address and an optional port number. If the port is ommitted, the default port number of 8529 is used.

To make the server listen to connections coming in for IP 192.168.173.13 on TCP/IP port 8529: 

    > bin/arangod --server.endpoint tcp://192.168.173.13:8529 


To make the server listen to connections coming in for IP 127.0.0.1 TCP/IP port 999: 

    > bin/arangod --server.endpoint tcp://127.0.0.1:999 


### SSL endpoints




SSL endpoints can be used for secure, encrypted connections to ArangoDB. The connection is secured using SSL. SSL is computationally intensive so using it will result in an (unavoidable) performance degradation when compared to plain-text requests.

The configuration options for the <tt>ssl</tt> endpoint type are the same as for <tt>tcp</tt> endpoints.

To make the server listen to SSL connections coming in for IP 192.168.173.13 on TCP/IP port 8529: 

    > bin/arangod --server.endpoint ssl://192.168.173.13:8529 


As multiple endpoints can be configured, ArangoDB can serve SSL and non-SSL requests in parallel, provided they use different ports: 

    > bin/arangod --server.endpoint tcp://192.168.173.13:8529 --server.endpoint ssl://192.168.173.13:8530


### Unix domain socket endpoints




The <tt>unix</tt> endpoint type can only be used if clients are on the same host as the <em>arangod</em> server. Connections will then be estabished using a Unix domain socket, which is backed by a socket descriptor file. This type of connection should be slightly more efficient than TCP/IP.

The configuration option for a <tt>unix</tt> endpoint type is the socket descriptor filename:

To make the server use a Unix domain socket with filename <tt>/var/run/arango.sock</tt>: 

    > bin/arangod --server.endpoint unix:///var/run/arango.sock


<a name="1NewFeatures11RequestHandling"></a>

### Improved HTTP Request Handling 

### Error Handling




ArangoDB 1.1 better handles malformed HTTP requests than ArangoDB 1.0 did. When it encounters an invalid HTTP request, it might answer with some HTTP status codes that ArangoDB 1.0 did not use:


<ul><li><tt>HTTP 411 Length Required</tt> will be returned for requests that have a negative value in their <tt>Content-Length</tt> HTTP header.</li>
<li><tt>HTTP 413 Request Entity Too Large</tt> will be returned for too big requests. The maximum size is 512 MB at the moment.</li>
<li><tt>HTTP 431 Request Header Field Too Large</tt> will be returned for requests with too long HTTP headers. The maximum size per header field is 1 MB at the moment.</li>
</ul>


For requests that are not completely shipped from the client to the server, the server will allow the client 90 seconds of time before closing the dangling connection.

If the <tt>Content-Length</tt> HTTP header in an incoming request is set and contains a value that is less than the length of the HTTP body sent, the server will return a <tt>HTTP 400 Bad Request</tt>.

### Keep-Alive




In version 1.1, ArangoDB will behave as follows when it comes to HTTP keep-alive:


<ul><li>if a client sends a <tt>Connection: close</tt> HTTP header, the server will close the connection as requested</li>
<li>if a client sends a <tt>Connection: keep-alive</tt> HTTP header, the server will not close the connection but keep it alive as requested</li>
<li>if a client does not send any <tt>Connection</tt> HTTP header, the server will assume <em>keep-alive</em> if the request was an HTTP/1.1 request, and <em>close</em> if the request was an HTTP/1.0 request</li>
<li>dangling keep-alive connections will be closed automatically by the server after a configurable amount of seconds. To adjust the value, use the new server option <tt>--server.keep-alive-timeout</tt>.</li>
<li>Keep-alive can be turned off in ArangoDB by setting <tt>--server.keep-alive-timeout</tt> to a value of <tt>0</tt>.</li>
</ul>


### Configurable Backlog




ArangoDB 1.1 adds an option <tt>--server.backlog-size</tt> to configure the system backlog size. The backlog size controls the maximum number of queued connections and is used by the listen() system call.

The default value in ArangoDB is 10, the maximum value is platform-dependent.

<a name="1NewFeatures11V8Options"></a>

### Using V8 Options 

To use arbitrary options the V8 engine provides, ArangoDB 1.1 introduces a new startup option <tt>--javascript.v8-options</tt>. All options that shall be passed to V8 without being interpreted by ArangoDB can be put inside this option. ArangoDB itself will ignore these options and will let V8 handle them. It is up to V8 to handle these options and complain about wrong options. In case of invalid options, V8 may refuse to start, which will also abort the startup of ArangoDB.

To get a list of all options that the V8 engine in the currently used version of ArangoDB supports, you can use the value <tt>--help</tt>, which will just be passed through to V8: 

    > bin/arangod --javascript.v8-options "--help" /tmp/voctest


<a name="1NewFeatures11Other"></a>

### Other Improvements 

### Smaller Hash Indexes




Some internal structures have been adjusted in ArangoDB 1.1 so that hash index entries consume considerably less memory.

Installations may benefit if they use unique or non-unqiue hash indexes on collections.

### arangoimp




<em>arangoimp</em> now allows specifiying the end-of-line (EOL) character of the input file. This allows better support for files created on Windows systems with <tt>\r\\n</tt> EOLs.

<em>arangoimp</em> also supports importing input files in TSV format. TSV is a simple separated format such as CSV, but with the tab character as the separator, no quoting for values and thus no support for line breaks inside the values.

### libicu




ArangoDB uses ICU - International Components for Unicode (icu-project.org) for string sorting and string normalization.

ArangoDB 1.1 adds the option <tt>--default-language</tt> to select a locale for sorting and comparing strings. The default locale is set to be the system locale on that platform. 


