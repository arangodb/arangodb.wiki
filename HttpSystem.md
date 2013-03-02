# HTTP Interface for Administration and Monitoring

 <a href="HttpBatch">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpUser">next</a> 


<ul><li><a href="HttpSystem">HTTP Interface for Administration and Monitoring</a>
<ul><li><a href="HttpSystem#wiki-1HttpSystemLog">GET /_admin/log</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemStatus">GET /_admin/status</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemRoutingReloads">POST /_admin/routing/reload</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemFlushServerModules">POST /_admin/modules/flush</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemConnectionStatistics">GET /_admin/connection-statistics</a></li>
<li><a href="HttpSystem#wiki-1HttpSystemRequestStatistics">GET /_admin/request-statistics</a> </li>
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

Returns all log entries upto <tt>log-level</tt>. Note that <tt>log-level</tt> must be:


<ul><li><tt>fatal</tt> / <tt>0</tt></li>
<li><tt>error</tt> / <tt>1</tt></li>
<li><tt>warning</tt> / <tt>2</tt></li>
<li><tt>info</tt> / <tt>3</tt></li>
<li><tt>debug</tt> / <tt>4</tt></li>
</ul>


 <tt>GET /_admin/log?level=<tt>log-level</tt> </tt>

Returns all log entries of <tt>log-level</tt>. Note that <tt>level=</tt> and <tt>upto=</tt> are mutably exclusive.

 <tt>GET /_admin/log?size=<tt>size</tt>&offset= <tt>offset</tt> </tt>

Paginates the result. Skip the first <tt>offset</tt> entries and limit the number of returned log-entries to <tt>size</tt>.

 <tt>GET /_admin/log?start=<tt>lid</tt> </tt>

Returns all log entries such that their log-entry identifier is greater or equal to <tt>lid</tt>.

 <tt>GET /_admin/log?sort=<tt>direction</tt> </tt>

Sort the log-entries either ascending if <tt>direction</tt> is <tt>asc</tt>, or descending if it is <tt>desc</tt> according to their <tt>lid</tt>. Note that the <tt>lid</tt> imposes a chronological order.

 <tt>GET /_admin/log?search=<tt>text</tt> </tt>

Only return the log-entries containing the <tt>text</tt> string. 

<a name="1HttpSystemStatus"></a>


 <tt>GET /_admin/status</tt> - reads the system status

 <tt>GET /_admin/status</tt>

The call returns an object with the following attributes:


<ul><li><tt>system.userTime</tt>: Amount of time that this process has been scheduled in user mode, measured in clock ticks divided by sysconf(_SC_CLK_TCK) aka seconds.</li>
</ul>



<ul><li><tt>system.systemTime</tt>: mount of time that this process has been scheduled in kernel mode, measured in clock ticks divided by sysconf(_SC_CLK_TCK) aka seconds.</li>
</ul>



<ul><li><tt>system.numberOfThreads</tt>: Number of threads in this process.</li>
</ul>



<ul><li><tt>system.residentSize</tt>: Resident Set Size: number of pages the process has in real memory. This is just the pages which count toward text, data, or stack space. This does not include pages which have not been demand-loaded in, or which are swapped out.</li>
</ul>



<ul><li><tt>system.virtualSize</tt>: Virtual memory size in bytes.</li>
</ul>



<ul><li><tt>system.minorPageFaults</tt>: The number of minor faults the process has made which have not required loading a memory page from disk.</li>
</ul>



<ul><li><tt>system.majorPageFaults</tt>: The number of major faults the process has made which have required loading a memory page from disk. </li>
</ul>


<a name="1HttpSystemFlushServerModules"></a>


 <tt>POST /_admin/modules/flush</tt> - flushs the module cache

 <tt>POST /_admin/modules/flush</tt>

The call flushes the modules cache on the server. See <a href="JSModules#wiki-1JSModulesCache">Modules Cache</a> for details about this cache. 

<a name="1HttpSystemRoutingReloads"></a>


 <tt>POST /_admin/routing/reload</tt> - reloads the routing collection

 <tt>POST /_admin/routing/reload</tt>

The reloads the routing information from the collection <tt>routing</tt>. 

<a name="1HttpSystemConnectionStatistics"></a>


 <tt>GET /_admin/connection-statistics</tt> - reads the connection statistics

 <tt>GET /_admin/connection-statistics?granularity=<tt>granularity</tt>&figures= <tt>figures</tt>&length= <tt>length</tt> </tt>

The call returns statistics about the current and past requests. The following parameter control which information is returned.


<ul><li> <tt>granularity</tt>: use <tt>minutes</tt> for a granularity of minutes, <tt>hours</tt> for hours, and <tt>days</tt> for days. The default is <tt>minutes</tt>.</li>
</ul>



<ul><li> <tt>figures</tt>: a list of figures, comma-separated. Possible figures are <tt>httpConnections</tt>. You can use <tt>all</tt> to get all figures. The default is <tt>httpConnections</tt>.</li>
</ul>



<ul><li> <tt>length</tt>: If you want a time series, the maximal length of the series as integer. You can use <tt>all</tt> to get all available information. You can use <tt>current</tt> to get the latest interval.</li>
</ul>


The returned statistics objects contains information of the request figures.


<ul><li><tt>resolution</tt>: the resolution in seconds aka granularity. The length of the time intervals.</li>
</ul>



<ul><li><tt>start</tt>: a list of time stamps in seconds since 1970-01-01. Each entry marks the start of an interval for which the figures were computed. The length of the interval is given by <tt>resolution</tt>.</li>
</ul>



<ul><li><tt>length</tt>: the number of returned intervals.</li>
</ul>



<ul><li><tt>totalLength</tt>: the number of available intervals.</li>
</ul>



<ul><li><tt>httpConnections</tt>: the number of opened http connections during the interval.</li>
</ul>



<ul><li><tt>httpDuration</tt>: the distribution of the duration of the closed http connections during the interval.</li>
</ul>


If <tt>length</tt> is <tt>current</tt> the figures for the current interval are returned.



A time-series:



    > curl -dump http://localhost:8529/_admin/connection-statistics?granularity=minutes&length=all
    
    {
      "resolution" : 60,
      "start" : [1341839640, 1341839700],
      "length" : 2,
      "totalLength" : 120,
      "httpConnections" : {
        "count" : [196372, 624436],
        "perSecond" : [3272.86, 10407.26]
      },
      "httpDuration" : {
        "cuts" : [0.1, 1, 60],
        "count" : [196365, 624434],
        "mean" : [0.000534, 0.0006742],
        "min": [0.0, 0.0],
        "distribution" : [[196260, 0, 105, 0], [624013, 0, 421, 0]]
      }
    }


The current figures:



    > curl -dump http://localhost:8529/_admin/connection-statistics?granularity=minutes&length=current
    
    {
      "resolution" : 60,
      "start" : 1341839700,
      "httpConnections" : {
        "count" : 761678,
        "perSecond" : 12694.63
      },
      "httpDuration" : {
        "cuts" : [0.1, 1, 60],
        "count":761654,
        "mean" : 0.00065909192362936456,
        "min" : 0.0,
        "distribution" : [761152, 0, 502, 0]
      }
    }


<a name="1HttpSystemRequestStatistics"></a>


 <tt>GET /_admin/request-statistics</tt> - reads the request statistics

 <tt>GET /_admin/request-statistics?granularity=<tt>granularity</tt>&figures= <tt>figures</tt>&length= <tt>length</tt> </tt>

The call returns statistics about the current and past requests. The following parameter control which information is returned.


<ul><li> <tt>granularity</tt>: use <tt>minutes</tt> for a granularity of minutes, <tt>hours</tt> for hours, and <tt>days</tt> for days. The default is <tt>minutes</tt>.</li>
</ul>



<ul><li> <tt>figures</tt>: a list of figures, comma-separated. Possible figures are <tt>totalTime</tt>, <tt>queueTime</tt>, <tt>requestTime</tt>, <tt>bytesSent</tt>, and <tt>bytesReceived</tt>. You can use <tt>all</tt> to get all figures. The default is <tt>totalTime</tt>, <tt>bytesSent</tt>, and <tt>bytesReceived</tt>.</li>
</ul>



<ul><li> <tt>length</tt>: If you want a time series, the maximal length of the series as integer. You can use <tt>all</tt> to get all available information. You can use <tt>current</tt> to get the latest interval.</li>
</ul>


The returned statistics objects contains information of the request figures.


<ul><li><tt>resolution</tt>: the resolution in seconds aka granularity. The length of the time intervals.</li>
</ul>



<ul><li><tt>start</tt>: a list of time stamps in seconds since 1970-01-01. Each entry marks the start of an interval for which the figures were computed. The length of the interval is given by <tt>resolution</tt>.</li>
</ul>



<ul><li><tt>length</tt>: the number of returned intervals.</li>
</ul>



<ul><li><tt>totalLength</tt>: the number of available intervals.</li>
</ul>



<ul><li><tt>totalTime</tt>: the distribution of the total time.</li>
</ul>



<ul><li><tt>queueTime</tt>: the distribution of the queue time.</li>
</ul>



<ul><li><tt>requestTime</tt>: the distribution of the request time.</li>
</ul>



<ul><li><tt>bytesSent</tt>: the distribution of the number of bytes sent.</li>
</ul>



<ul><li><tt>bytesReceived</tt>: the distribution of the number of bytes received.</li>
</ul>


A distribution contains the following fields:


<ul><li><tt>count</tt>: a list describing the number of requests per time interval. This corresponds to the field <tt>start</tt>.</li>
</ul>



<ul><li><tt>mean</tt>: a list describing the mean of the values per time interval. This corresponds to the field <tt>start</tt>.</li>
</ul>



<ul><li><tt>min</tt>: a list describing the minimum of the values per time interval. This corresponds to the field <tt>start</tt>.</li>
</ul>



<ul><li><tt>max</tt>: a list describing the maximum of the values per time interval. This corresponds to the field <tt>start</tt>.</li>
</ul>



<ul><li><tt>cuts</tt>: a list [N1, N2, ... Nx] of numbers defining the intervals for the figure. The first interval is [0 .. N1), the last interval is [Nx .. INF).</li>
</ul>



<ul><li><tt>distribution</tt>: a list describing the distribution of the values per time interval. This corresponds to the field <tt>start</tt>. Each entry of the list is again a list. This list describes the number of requests per cut and corresponds to the fieldcuts}.</li>
</ul>


If <tt>length</tt> is <tt>current</tt> the figures for the current interval are returned.



A time-series:



    > curl -dump http://localhost:8529/_admin/request-statistics?granularity=minutes&figures=all&length=all
    
    HTTP/1.1 200 OK
    {
      "resolution" : 60,
      "start" : [1341497760, 1341497820],
      "length" : 2,
      "totalLength" : 120,
    
      "totalTime" : {
        "cuts" : [0.01, 0.05, 0.1, 0.2, 0.5, 1],
        "count" : [1, 0],
        "mean" : [0.0, 0.0],
        "min" : [0.0, "INF"],
        "max" : [0.0, "-INF"],
        "distribution" : [[1, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0]]
      },
    
      "queueTime": { 
        "cuts" : [0.01, 0.05, 0.1, 0.2, 0.5, 1],
        "count" : [0, 0],
        "mean" : [0.0, 0.0],
        "min" : ["INF", "INF"],
        "max" : ["-INF", "-INF"],
        "distribution" : [[0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0]]
      },
    
      "requestTime" : {
        "cuts" : [0.01, 0.05, 0.1, 0.2, 0.5, 1],
        "count" : [1, 0],
        "mean" : [0.0, 0.0],
        "min" : [0.0, "INF"],
        "max" : [0.0, "-INF"],
        "distribution" : [[1, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0]]
      },
    
      "bytesSent" : {
        "cuts" : [250, 1000, 2000, 5000, 10000],
        "count" : [1, 0],
        "mean" : [1045, 0.0],
        "min" : [1045, "INF"],
        "max" : [1045, "-INF"],
        "distribution" : [[0, 0, 1, 0, 0, 0], [0, 0, 0, 0, 0, 0]]
      },
     
      "bytesReceived" : {
        "cuts" : [250, 1000, 2000, 5000, 10000],
        "count" : [1, 0],
        "mean" : [232, 0.0],
        "min" : [232, "INF"],
        "max" : [232, "-INF"],
        "distribution" : [[1, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0]]
      }
    }
    


The current figures:



    > curl -dump http://localhost:8529/_admin/request-statistics?granularity=minutes&figures=all&length=current
    
    HTTP/1.1 200 OK
    {
      "resolution" : 60,
      "start" : 1341499020,
    
      "totalTime" : {
        "cuts" : [0.01, 0.05, 0.1, 0.2, 0.5, 1],
        "count" : 38611,
        "mean" : 0.000051798710212115704,
        "min" : 0.0000005564,
        "max" : 1,
        "distribution" : [38609, 0, 0, 0, 0, 0, 2]
      },
    
      "queueTime" : {
        "cuts" : [0.01, 0.05, 0.1, 0.2, 0.5, 1],
        "count" : 0,
        "mean" : 0.0,
        "min" : "INF",
        "max" : "-INF",
        "distribution" : [0, 0, 0, 0, 0, 0, 0]
      },
    
      "requestTime" : {
        "cuts" : [0.01, 0.05, 0.1, 0.2, 0.5, 1],
        "count" : 38611,
        "mean" : 0.000025899355106057852,
        "min" : 0.00000174684866,
        "max" : 1,
        "distribution" : [38610, 0, 0, 0, 0, 0, 1]
      },
    
      "bytesSent" : {
        "cuts" : [250, 1000, 2000, 5000, 10000],
        "count" : 38611,
        "mean" : 204.18145088187304736,
        "min" : 168,
        "max" : 6477,
        "distribution" : [38609, 1, 0, 0, 1, 0]
      },
    
      "bytesReceived" : {
        "cuts" : [250, 1000, 2000, 5000, 10000],
        "count" : 38611,
        "mean" : 131.0053352671518496208,
        "min" : 120,
        "max" : 236,
        "distribution" : [38611, 0, 0, 0, 0, 0]
      }
    }



