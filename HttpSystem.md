# HTTP Interface for Administration and Monitoring

This is an introduction to AvocadoDB's Http interface for administration and monitoring of the server.

<hr>

 <ol><li><a href="HttpSystem#wiki-1HttpSystemStatus">HttpSystemStatus</a> </li></ol>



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

 


