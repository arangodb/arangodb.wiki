# HTTP Interface for Administration and Monitoring

 <a href="HttpBatch">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpUser">next</a> 
<ul><li><a href="HttpSystem">HTTP Interface for Administration and Monitoring</a>
<ul><li><a href="HttpSystem#wiki-1HttpSystemLog">GET /_admin/log</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemRoutingReloads">POST /_admin/routing/reload</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemFlushServerModules">POST /_admin/modules/flush</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemAdminStatistics">GET /_admin/statistics</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemAdminStatisticsDescription">GET /_admin/statistics-descriptions</a> </li>
</ul>
</li>
</ul>


  This is an introduction to ArangoDB's Http interface for administration and monitoring of the server.

<a name="1HttpSystemLog"></a>
 <tt>GET /_admin/log</tt> - reads the log information

 <tt>GET /_admin/log</tt>

Returns all fatal, error, warning or info log messages.

The returned object contains the attributes:


<ul><li><tt>lid</tt>: a list of log-entry identifiers. Each log message is uniquely identified by its <tt>lid</tt> and the identifiers are in ascending order.</li>
</ul>



<ul><li><tt>level</tt>: a list of the log-level of the log-entry.</li>
</ul>



<ul><li><tt>timestamp</tt>: a list of the timestamp as seconds since 1970-01-01 of the log-entry.</li>
</ul>



<ul><li><tt>text</tt>: a list of the text of the log-entry.</li>
</ul>



<ul><li><tt>totalAmount</tt>: the total amount of log entries before pagination.</li>
</ul>


 <tt>GET /_admin/log?upto=<tt>log-level</tt> </tt>

Returns all log entries upto  <tt>log-level</tt>. Note that  <tt>log-level</tt> must be:


<ul><li><tt>fatal</tt> / <tt>0</tt></li>
<li><tt>error</tt> / <tt>1</tt></li>
<li><tt>warning</tt> / <tt>2</tt></li>
<li><tt>info</tt> / <tt>3</tt></li>
<li><tt>debug</tt> / <tt>4</tt></li>
</ul>


 <tt>GET /_admin/log?level=<tt>log-level</tt> </tt>

Returns all log entries of  <tt>log-level</tt>. Note that <tt>level=</tt> and <tt>upto=</tt> are mutably exclusive.

 <tt>GET /_admin/log?size=<tt>size</tt>&offset= <tt>offset</tt> </tt>

Paginates the result. Skip the first  <tt>offset</tt> entries and limit the number of returned log-entries to  <tt>size</tt>.

 <tt>GET /_admin/log?start=<tt>lid</tt> </tt>

Returns all log entries such that their log-entry identifier is greater or equal to <tt>lid</tt>.

 <tt>GET /_admin/log?sort=<tt>direction</tt> </tt>

Sort the log-entries either ascending if  <tt>direction</tt> is <tt>asc</tt>, or descending if it is <tt>desc</tt> according to their <tt>lid</tt>. Note that the <tt>lid</tt> imposes a chronological order.

 <tt>GET /_admin/log?search=<tt>text</tt> </tt>

Only return the log-entries containing the  <tt>text</tt> string. 



<a name="1HttpSystemFlushServerModules"></a>
 <tt>POST /_admin/modules/flush</tt> - flushs the module cache

 <tt>POST /_admin/modules/flush</tt>

The call flushes the modules cache on the server. See <a href="JSModules#wiki-1JSModulesCache">Modules Cache</a> for details about this cache. 



<a name="1HttpSystemRoutingReloads"></a>
 <tt>POST /_admin/routing/reload</tt> - reloads the routing collection

 <tt>POST /_admin/routing/reload</tt>

The reloads the routing information from the collection <tt>routing</tt>. 



<a name="1HttpSystemAdminStatistics"></a>
 <tt>GET /_admin/statistics</tt> - reads the statistics

 Returns the statistics information. The returned objects contains the statistics figures group together according to the description returned by <tt>_admin/statistics-description</tt>. For instance, to access a figure <tt>userTime</tt> from the group <tt>system</tt>, you first select the sub-object describing the group stored in <tt>system</tt> and in that sub-object the value for <tt>userTime</tt> is stored in the attribute of the same name.

In case of a distribution, the returned object contains the total count in <tt>count</tt> and the distribution list in <tt>counts</tt>. The sum (or total) of the individual values is returned in <tt>sum</tt>.



 Statistics were returned successfully.





    unix> curl --dump - http://localhost:8529/_admin/statistics
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    { 
      "system" : { 
        "minorPageFaults" : 15943, 
        "majorPageFaults" : 1468, 
        "userTime" : 2.263013, 
        "systemTime" : 0.534675, 
        "numberOfThreads" : 15, 
        "residentSize" : 30121984, 
        "virtualSize" : 4935065600 
      }, 
      "client" : { 
        "httpConnections" : 1, 
        "connectionTime" : { 
          "sum" : 0, 
          "count" : 0, 
          "counts" : [ 
            0, 
            0, 
            0, 
            0 
          ] 
        }, 
        "totalTime" : { 
          "sum" : 3.4207284450531006, 
          "count" : 54, 
          "counts" : [ 
            17, 
            20, 
            5, 
            6, 
            6, 
            0, 
            0 
          ] 
        }, 
        "requestTime" : { 
          "sum" : 3.3930552005767822, 
          "count" : 54, 
          "counts" : [ 
            19, 
            18, 
            5, 
            6, 
            6, 
            0, 
            0 
          ] 
        }, 
        "queueTime" : { 
          "sum" : 0.00289154052734375, 
          "count" : 53, 
          "counts" : [ 
            53, 
            0, 
            0, 
            0, 
            0, 
            0, 
            0 
          ] 
        }, 
        "bytesSent" : { 
          "sum" : 35387, 
          "count" : 54, 
          "counts" : [ 
            13, 
            27, 
            13, 
            1, 
            0, 
            0 
          ] 
        }, 
        "bytesReceived" : { 
          "sum" : 9278, 
          "count" : 54, 
          "counts" : [ 
            52, 
            2, 
            0, 
            0, 
            0, 
            0 
          ] 
        } 
      }, 
      "error" : false, 
      "code" : 200 
    }
    
 



<a name="1HttpSystemAdminStatisticsDescription"></a>
 <tt>GET /_admin/statistics-description</tt> - statistics description

 Returns a description of the statistics returned by <tt>/_admin/statistics</tt>. The returned objects contains a list of statistics groups in the attribute <tt>groups</tt> and a list of statistics figures in the attribute <tt>figures</tt>.

A statistics group is described by


<ul><li><tt>group</tt>: The identifier of the group.</li>
<li><tt>name</tt>: The name of the group.</li>
<li><tt>description</tt>: A description of the group.</li>
</ul>


A statistics figure is described by


<ul><li><tt>group</tt>: The identifier of the group to which this figure belongs.</li>
<li><tt>identifier</tt>: The identifier of the figure. It is unique within the group.</li>
<li><tt>name</tt>: The name of the figure.</li>
<li><tt>description</tt>: A description of the group.</li>
<li><tt>type</tt>: Either <tt>current</tt>, <tt>accumulated</tt>, or <tt>distribution</tt>.</li>
<li><tt>cuts</tt>: The distribution vector.</li>
<li><tt>units</tt>: Units in which the figure is measured.</li>
</ul>




 Description was returned successfully.





    unix> curl --dump - http://localhost:8529/_admin/statistics-description
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    { 
      "groups" : [ 
        { 
          "group" : "system", 
          "name" : "Process Statistics", 
          "description" : "Statistics about the ArangoDB process" 
        }, 
        { 
          "group" : "client", 
          "name" : "Client Statistics", 
          "description" : "Statistics about the clients connecting to the server." 
        } 
      ], 
      "figures" : [ 
        { 
          "group" : "system", 
          "identifier" : "userTime", 
          "name" : "User Time", 
          "description" : "Amount of time that this process has been scheduled in user mode, measured in clock ticks divided by sysconf(_SC_CLK_TCK) aka seconds.", 
          "type" : "accumulated", 
          "units" : "seconds" 
        }, 
        { 
          "group" : "system", 
          "identifier" : "systemTime", 
          "name" : "System Time", 
          "description" : "Amount of time that this process has been scheduled in kernel mode, measured in clock ticks divided by sysconf(_SC_CLK_TCK) aka seconds.", 
          "type" : "accumulated", 
          "units" : "seconds" 
        }, 
        { 
          "group" : "system", 
          "identifier" : "numberOfThreads", 
          "name" : "Number of Threads", 
          "description" : "Number of threads in this process.", 
          "type" : "current", 
          "units" : "number" 
        }, 
        { 
          "group" : "system", 
          "identifier" : "residentSize", 
          "name" : "Resident Set Size", 
          "description" : "The number of pages the process has in real memory. This is just the pages which count toward text, data, or stack space. This does not include pages which have not been demand-loaded in, or which are swapped out.", 
          "type" : "current", 
          "units" : "bytes" 
        }, 
        { 
          "group" : "system", 
          "identifier" : "virtualSize", 
          "name" : "Virtual Memory Size", 
          "description" : "The size of the virtual memory the process is using.", 
          "type" : "current", 
          "units" : "bytes" 
        }, 
        { 
          "group" : "system", 
          "identifier" : "minorPageFaults", 
          "name" : "Minor Page Faults", 
          "description" : "The number of minor faults the process has made which have not required loading a memory page from disk.", 
          "type" : "accumulated", 
          "units" : "number" 
        }, 
        { 
          "group" : "system", 
          "identifier" : "majorPageFaults", 
          "name" : "Major Page Faults", 
          "description" : "The number of major faults the process has made which have required loading a memory page from disk.", 
          "type" : "accumulated", 
          "units" : "number" 
        }, 
        { 
          "group" : "client", 
          "identifier" : "httpConnections", 
          "name" : "HTTP Client Connections", 
          "description" : "The number of http connections that are currently open.", 
          "type" : "current", 
          "units" : "number" 
        }, 
        { 
          "group" : "client", 
          "identifier" : "totalTime", 
          "name" : "Total Time", 
          "description" : "Total time needed to answer a request.", 
          "type" : "distribution", 
          "cuts" : [ 
            0.01, 
            0.05, 
            0.1, 
            0.2, 
            0.5, 
            1 
          ], 
          "units" : "seconds" 
        }, 
        { 
          "group" : "client", 
          "identifier" : "requestTime", 
          "name" : "Request Time", 
          "description" : "Request time needed to answer a request.", 
          "type" : "distribution", 
          "cuts" : [ 
            0.01, 
            0.05, 
            0.1, 
            0.2, 
            0.5, 
            1 
          ], 
          "units" : "seconds" 
        }, 
        { 
          "group" : "client", 
          "identifier" : "queueTime", 
          "name" : "Queue Time", 
          "description" : "Queue time needed to answer a request.", 
          "type" : "distribution", 
          "cuts" : [ 
            0.01, 
            0.05, 
            0.1, 
            0.2, 
            0.5, 
            1 
          ], 
          "units" : "seconds" 
        }, 
        { 
          "group" : "client", 
          "identifier" : "bytesSent", 
          "name" : "Bytes Sent", 
          "description" : "Bytes sents for a request.", 
          "type" : "distribution", 
          "cuts" : [ 
            250, 
            1000, 
            2000, 
            5000, 
            10000 
          ], 
          "units" : "bytes" 
        }, 
        { 
          "group" : "client", 
          "identifier" : "bytesReceived", 
          "name" : "Bytes Received", 
          "description" : "Bytes receiveds for a request.", 
          "type" : "distribution", 
          "cuts" : [ 
            250, 
            1000, 
            2000, 
            5000, 
            10000 
          ], 
          "units" : "bytes" 
        }, 
        { 
          "group" : "client", 
          "identifier" : "connectionTime", 
          "name" : "Connection Time", 
          "description" : "Total connection time of a client.", 
          "type" : "distribution", 
          "cuts" : [ 
            0.1, 
            1, 
            60 
          ], 
          "units" : "seconds" 
        } 
      ], 
      "error" : false, 
      "code" : 200 
    }
    
 

 


