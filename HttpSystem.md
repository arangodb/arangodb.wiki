# HTTP Interface for Administration and Monitoring

This is an introduction to AvocadoDB's Http interface for administration and monitoring of the server.

<hr>

 <ol><li><a href="HttpSystem#wiki-1HttpSystemStatus">HttpSystemStatus</a> </li><li><a href="HttpSystem#wiki-1HttpSystemLog">HttpSystemLog</a> </li></ol>



 <hr>



<a name="1HttpSystemStatus"></a>
<b>GET /_system/status</b>

The call returns an object with the following attributes:

<ul><li><tt>system.userTime</tt>: Amount of time that this process has been scheduled in user mode, measured in clock ticks divided by sysconf(_SC_CLK_TCK) aka seconds.</li></ul>


<ul><li><tt>system.systemTime</tt>: mount of time that this process has been scheduled in kernel mode, measured in clock ticks divided by sysconf(_SC_CLK_TCK) aka seconds.</li></ul>


<ul><li><tt>system.numberOfThreads</tt>: Number of threads in this process.</li></ul>


<ul><li><tt>system.residentSize</tt>: Resident Set Size: number of pages the process has in real memory. This is just the pages which count toward text, data, or stack space. This does not include pages which have not been demand-loaded in, or which are swapped out.</li></ul>


<ul><li><tt>system.virtualSize</tt>: Virtual memory size in bytes.</li></ul>


<ul><li><tt>system.minorPageFaults</tt>: The number of minor faults the process has made which have not required loading a memory page from disk.</li></ul>


<ul><li><tt>system.majorPageFaults</tt>: The number of major faults the process has made which have required loading a memory page from disk. </li></ul>



 <hr>



<a name="1HttpSystemLog"></a>
<b>GET /_admin/log</b>

Returns all fatal, error, warning or info log messages.

The returned object contains the attributes:

<ul><li><tt>lid</tt>: a list of log-entry identifiers. Each log message is uniquely identified by its <tt>lid</tt> and the identifiers are in ascending order.</li></ul>


<ul><li><tt>level</tt>: a list of the log-level of the log-entry.</li></ul>


<ul><li><tt>timestamp</tt>: a list of the timestamp as seconds since 1970-01-01 of the log-entry.</li></ul>


<ul><li><tt>text</tt>: a list of the text of the log-entry.</li></ul>


<ul><li><tt>totalAmount</tt>: the total amount of log entries before pagination.</li></ul>


<b>GET /_admin/log?upto=<em>log-level</em></b>

Returns all log entries upto <em>log-level</em>. Note that <em>log-level</em> must be:

<ul><li><tt>fatal</tt> / <tt>0</tt></li><li><tt>error</tt> / <tt>1</tt></li><li><tt>warning</tt> / <tt>2</tt></li><li><tt>info</tt> / <tt>3</tt></li><li><tt>debug</tt> / <tt>4</tt></li></ul>


<b>GET /_admin/log?level=<em>log-level</em></b>

Returns all log entries of <em>log-level</em>. Note that <tt>level=</tt> and <tt>upto=</tt> are mutably exclusive.

<b>GET /_admin/log?size=<em>size</em>&offset=<em>offset</em></b>

Paginates the result. Skip the first <em>offset</em> entries and limit the number of returned log-entries to <em>size</em>.

<b>GET /_admin/log?start=<em>lid</em></b>

Returns all log entries such that their log-entry identifier is greater or equal to <tt>lid</tt>.

<b>GET /_admin/log?sort=<em>direction</em></b>

Sort the log-entries either ascending if <em>direction</em> is <tt>asc</tt>, or descending if it is <tt>desc</tt> according to their <tt>lid</tt>. Note that the <tt>lid</tt> imposes a chronological order.

<b>GET /_admin/log?search=<em>text</em></b>

Only return the log-entries containing the <em>text</em> string. 


 <hr>

 


