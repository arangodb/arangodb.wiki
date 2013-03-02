# HTTP Handling in ArangoDB

 <a href="HttpMisc">prev</a> | <a href="ImplementorManual">home</a> | <a href="NamingConventions">next</a> 


<ul><li><a href="Communication">HTTP Handling in ArangoDB</a>
<ul><li><a href="Communication#wiki-1CommunicationKeepAlive">Keep-Alive and Authentication </a></li>
<li><a href="Communication#wiki-1CommunicationErrors">Error Handling </a></li>
<li><a href="Communication#wiki-1CommunicationCors">Cross Origin Resource Sharing (CORS) requests </a> </li>
</ul>
</li>
</ul>


 ArangoDB will always respond to client requests with HTTP 1.1. Clients should therefore support HTTP version 1.1.

<a name="1CommunicationKeepAlive"></a>

## Keep-Alive and Authentication 

ArangoDB supports HTTP keep-alive. If the client does not send a <tt>Connection</tt> header in its request, and the client uses HTTP version 1.1, ArangoDB will assume the client wants to keep alive the connection. If clients do not wish to use the keep-alive feature, they should explicitly indicate that by sending a <tt>Connection: Close</tt> HTTP header in the request.

ArangoDB will close connections automatically for clients that send requests using HTTP 1.0, except if they send an <tt>Connection: Keep-Alive</tt> header.

The default Keep-Alive timeout can be specified at server start using the <tt>\-\-server.keep\-alive\-timeout</tt> parameter.

Client authentication is done by using the <tt>Authorization</tt> HTTP header. ArangoDB supports Basic authentication.

Authentication is optional. To enforce authentication for incoming requested, the server must be started with the option <tt>\-\-server.disable-authentication</tt>. Please note that requests using the HTTP OPTIONS method will be answered by ArangoDB in any case, even if no authentication data is sent by the client or if the authentication data is wrong. This is required for handling CORS preflight requests (see <a href="Communication#wiki-1CommunicationCors">Cross Origin Resource Sharing (CORS) requests </a>). The response to an HTTP OPTIONS request will be generic and not expose any private data.

<a name="1CommunicationErrors"></a>

## Error Handling 

The following should be noted about how ArangoDB handles client errors in its HTTP layer:


<ul><li>ArangoDB will reject client requests with a negative value in the <tt>Content-Length</tt> request header with <tt>HTTP 411</tt> (Length Required).</li>
</ul>



<ul><li>if the client sends a <tt>Content-Length</tt> header with a value bigger than 0 for an HTTP GET, HEAD, or DELETE request, ArangoDB will process the request, but will write a warning to its log file.</li>
</ul>



<ul><li>when the client sends a <tt>Content-Length</tt> header that has a value that is lower than the actual size of the body sent, ArangoDB will respond with <tt>HTTP 400</tt> (Bad Request).</li>
</ul>



<ul><li>if clients send a <tt>Content-Length</tt> value bigger than the actual size of the body of the request, ArangoDB will wait for about 90 seconds for the client to complete its request. If the client does not send the remaining body data within this time, ArangoDB will close the connection. Clients should avoid sending such malformed requests as they will make ArangoDB block waiting for more data to arrive.</li>
</ul>



<ul><li>when clients send a body or a <tt>Content-Length</tt> value bigger than the maximum allowed value (512 MB), ArangoDB will respond with <tt>HTTP 413</tt> (Request Entity Too Large).</li>
</ul>



<ul><li>if the overall length of the HTTP headers a client sends for one request exceeds the maximum allowed size (1 MB), the server will fail with <tt>HTTP 431</tt> (Request Header Fields Too Large).</li>
</ul>



<ul><li>if clients request a HTTP method that is not supported by the server, ArangoDB will return with <tt>HTTP 405</tt> (Method Not Allowed). ArangoDB offers general support for the following HTTP methods:
<ul><li>GET</li>
<li>POST</li>
<li>PUT</li>
<li>DELETE</li>
<li>HEAD</li>
<li>PATCH</li>
<li>OPTIONS</li>
</ul>
Please note that not all server actions allow using all of these HTTP methods. You should look up up the supported methods for each method you intend to use in the manual.Requests using any other HTTP method (such as for example CONNECT, TRACE etc.) will be rejected by ArangoDB.</li>
</ul>


<a name="1CommunicationCors"></a>

## Cross Origin Resource Sharing (CORS) requests 

ArangoDB will automatically handle CORS requests as follows:


<ul><li>when the client sends an <tt>Origin</tt> HTTP header, ArangoDB will return a header <tt>access-control-allow-origin</tt> containing the value the client sent in the <tt>Origin</tt> header.</li>
</ul>



<ul><li>for non-trivial CORS requests, clients may issue a preflight request via an additional HTTP OPTIONS request. ArangoDB will automatically answer such preflight HTTP OPTIONS requests with an HTTP 200 response with an empty body. ArangoDB will return the following headers in the response:
<ul><li><tt>access-control-allow-origin</tt>: will contain the value that the client provided in the <tt>Origin</tt> header of the request</li>
</ul>

<ul><li><tt>access-control-allow-methods</tt>: will contain a list of all HTTP methods generally supported by ArangoDB. This list does not depend on the URL the client requested and is the same for all CORS requests.</li>
</ul>

<ul><li><tt>access-control-allow-headers</tt>: will contain exactly the value that the client has provided in the <tt>Access-Control-Request-Header</tt> header of the request. This header will only be returned if the client has specified the header in the request. ArangoDB will send back the original value without further validation.</li>
</ul>

<ul><li><tt>access-control-max-age</tt>: will return a cache lifetime for the preflight response as determined by ArangoDB.</li>
</ul>
</li>
</ul>



<ul><li>any <tt>access-control-allow-credentials</tt> header sent by the client is ignored by ArangoDB its value is not <tt>true</tt>. If a client sends a header value of <tt>true</tt>, ArangoDB will return the header <tt>access-control-allow-credentials: true</tt>, too.</li>
</ul>


Note that CORS preflight requests will probably not send any authentication data with them. One of the purposes of the preflight request is to check whether the server accepts authentication or not.

A consequence of this is that ArangoDB will allow requests using the HTTP OPTIONS method without credentials, even when the server is run with authentication enabled.

The response to the HTTP OPTIONS request will however be a generic response that will not expose any private data and thus can be considered "safe" even without credentials. 


