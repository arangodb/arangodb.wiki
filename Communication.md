# HTTP Handling in ArangoDB

ArangoDB will always respond to client requests with HTTP 1.1. Clients should therefore support HTTP version 1.1.

ArangoDB supports HTTP keep-alive. If the client does not send a <tt>Connection</tt> header in its request, ArangoDB will assume the client wants to keep alive the connection. If clients do not wish to use the keep-alive feature, they should explicitly indicate that by sending a <tt>Connection: Close</tt> HTTP header in the request.

Client authentication is done by using the <tt>Authorization</tt> HTTP header. ArangoDB supports Basic authentication.

Authentication is optional if the server has been started with the option <tt>--server.disable-authentication</tt>.

The following should be noted about how ArangoDB handles client errors in its HTTP layer:

<ul><li>ArangoDB will reject client requests with a negative value in the <tt>Content-Length</tt> request header with <tt>HTTP 411</tt> (Length Required).</li></ul>


<ul><li>if the client sends a <tt>Content-Length</tt> header with a value bigger than 0 for an HTTP GET, HEAD, or DELETE request, ArangoDB will process the request, but will write a warning to its log file.</li></ul>


<ul><li>when the client sends a <tt>Content-Length</tt> header that has a value that is lower than the actual size of the body sent, ArangoDB will respond with <tt>HTTP 400</tt> (Bad Request).</li></ul>


<ul><li>if clients send a <tt>Content-Length</tt> value bigger than the actual size of the body of the request, ArangoDB will wait for about 90 seconds for the client to complete its request. If the client does not send the remaining body data within this time, ArangoDB will close the connection.</li></ul>


<ul><li>when clients send a body or a <tt>Content-Length</tt> value bigger than the maximum allowed value (512 MB), ArangoDB will respond with <tt>HTTP 413</tt> (Request Entity Too Large).</li></ul>


<ul><li>if the overall length of the HTTP headers a client sends for one request exceeds the maximum allowed size (1 MB), the server will fail with <tt>HTTP 431</tt> (Request Header Fields Too Large).</li></ul>


<ul><li>if clients request a HTTP method that is not supported by the server, ArangoDB will return with <tt>HTTP 405</tt> (Method Not Allowed). Generally supported methods are:<ul><li>GET</li><li>POST</li><li>PUT</li><li>DELETE</li><li>HEAD</li><li>PATCH</li></ul>
</li></ul>


Please note that not all server actions allow using all of these HTTP methods. You should look up up the supported methods for each method you intend to use in the manual. 


