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

Returns an object containing the server name in the <tt>server</tt> attribute, and the current server version in the <tt>version</tt> attribute.





    > curl -X GET --dump - http://localhost:8529/_admin/version
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "server": "arango",
      "version": "1.3.devel"
    }


 <tt>GET /_admin/version?details=true</tt>

If the optional URL parameter <tt>details</tt> is set to <tt>true</tt>, then more server version details are returned in the <tt>details</tt> attribute. The details are returned as pairs of attribute name and value, which are all strings. The number of attributes may vary, depending on the server built and configuration.





    > curl -X GET --dump - http://localhost:8529/_admin/version?details=true
    
    HTTP/1.1 200 OK
    content-type: application/json; charset=utf-8
    
    {
      "server": "arango",
      "version": "1.3.devel"
      "details": {
        "build-date": "Mar  8 2013 22:06:49",
        "configure": "'./configure' '--enable-maintainer-mode' '--enable-relative' '--enable-all-in-one-icu' '--enable-all-in-one-v8'","icu-version":"49.1.2",
        "libev-version": "4.11",
        "openssl-version": "OpenSSL 1.0.1 14 Mar 2012",
        "repository-version": "heads/devel-0-gdd446b51dd713656d0f3dc50e94e3ea88cd72a86", 
        "server-version": "1.3.devel",
        "v8-version":"3.16.14.1"
      }
    }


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



