# HTTP Interface for Miscellaneous functions

 <a href="HttpUser">prev</a> | <a href="ImplementorManual">home</a> | <a href="Communication">next</a> 


<ul><li><a href="HttpMisc">HTTP Interface for Miscellaneous functions</a>
<ul><li><a href="HttpMisc#wiki-1HttpMiscVersion">GET /_admin/version</a></li>
<li><a href="HttpMisc#wiki-1HttpMiscTime">GET /_admin/time</a></li>
<li><a href="HttpMisc#wiki-1HttpMiscEcho">GET /_admin/echo</a> </li>
</ul>
</li>
</ul>


 This is an overview of ArangoDB's HTTP interface for miscellaneous functions.

<a name="1HttpMiscVersion"></a>


 <tt>GET /_admin/version</tt> - returns the server version number

 <tt>GET /_admin/version</tt>

Returns an object containing the current server version in the <tt>version</tt> attribute.

<a name="1HttpMiscTime"></a>


 <tt>GET /_admin/time</tt> - returns the system time

 <tt>GET /_admin/time</tt>

The call returns an object with the attribute <tt>time</tt>. This contains the current system time as a Unix timestamp with microsecond precision. 

<a name="1HttpMiscEcho"></a>


 <tt>GET /_admin/echo</tt> - returns the current request

 <tt>GET /_admin/echo</tt>

The call returns an object with the following attributes:


<ul><li><tt>headers</tt>: a list of HTTP headers received</li>
</ul>



<ul><li><tt>requestType</tt>: the HTTP request method (e.g. GET)</li>
</ul>



<ul><li><tt>parameters</tt>: list of URL parameters received </li>
</ul>



