# HTTP Interface for Miscellaneous functions

This is an overview of ArangoDB's HTTP interface for miscellaneous functions.

<ul><li><a href="HttpMisc">HTTP Interface for Miscellaneous functions</a> <ul><li><a href="HttpMisc#wiki-1HttpMiscVersion">GET /_admin/version</a> </li><li><a href="HttpMisc#wiki-1HttpMiscTime">GET /_admin/time</a> </li><li><a href="HttpMisc#wiki-1HttpMiscEcho">GET /_admin/echo</a> </li></ul>
</li></ul>


  <a name="1HttpMiscVersion"></a>
 XMLMISSING GET /_admin/version XMLMISSING returns the server version number XMLMISSING 

 XMLMISSING GET /_admin/version XMLMISSING 

Returns an object containing the current server version in the <tt>version</tt> attribute.



<a name="1HttpMiscTime"></a>
 XMLMISSING GET /_admin/time XMLMISSING returns the system time XMLMISSING 

 XMLMISSING GET /_admin/time XMLMISSING 

The call returns an object with the attribute <tt>time</tt>. This contains the current system time as a Unix timestamp with microsecond precision. 



<a name="1HttpMiscEcho"></a>
 XMLMISSING GET /_admin/echo XMLMISSING returns the current request XMLMISSING 

 XMLMISSING GET /_admin/echo XMLMISSING 

The call returns an object with the following attributes:

<ul><li><tt>headers</tt>: a list of HTTP headers received</li></ul>


<ul><li><tt>requestType</tt>: the HTTP request method (e.g. GET)</li></ul>


<ul><li><tt>parameters</tt>: list of URL parameters received </li></ul>


 


