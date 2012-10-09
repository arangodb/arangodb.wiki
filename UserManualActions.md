# Arango Actions

Please note, that user Actions in ArangoDB are still preliminary and details are subject to change.

<hr>

<ul><li><a href="UserManualActions">Arango Actions</a> <ul><li><a href="UserManualActions#wiki-1UserManualActionsIntro">Introduction to User Actions</a> </li><li><a href="UserManualActions#wiki-1UserManualActionsHelloWorld">A Hello World Example</a> </li><li><a href="UserManualActions#wiki-1UserManualActionsHelloJson">A Hello World Example for JSON</a> </li><li><a href="UserManualActions#wiki-1UserManualActionsEcho">A Dynamic Example</a> </li><li><a href="UserManualActions#wiki-1UserManualActionsDYO">Define Your Own Callback</a> </li><li><a href="UserManualActions#wiki-1UserManualActionsAdvanced">Advanced Usages</a> </li></ul>
</li></ul>



<hr>

 

<a name="1UserManualActionsIntro"></a>

## Introduction to User Actions

In some ways the communication layer of the ArangoDB server behaves like a Web server. Unlike a Web server, it normally responses to HTTP requests by delivering JSON objects. Remember, documents in the database are just JSON objects. So, most of the time the HTTP response will contain a JSON document from the database as body. You can extract the documents stored in the database using HTTP <tt>GET</tt>. You can store documents using HTTP <tt>POST</tt>.

However, there is something more. You can write small sniplets - so called actions - to extend the database. The idea of actions is that sometimes it is better to store parts of the business logic within AnrangoDB.

The simplest example is the age of a person. Assume you store information about people in your database. It is an anti-pattern to store the age, because it changes every now and then. Therefore, you normally store the birthday and let the client decide what to do with it. However, if you have many different clients, it might be easier to enrich the person document with the age using actions once on the server side.

Or, for instance, if you want to apply some statistics to large data-sets and you cannot easily express this as query. You can define a action instead of transferring the whole data to the client and do the computation on the client.

Actions are also useful if you want to restrict and filter data according to some complex permission system.

The ArangoDB server can deliver all kinds of information, JSON being only one possible format. You can also generate HTML or images. However, a Web server is normally better suited for the task as it also implements various caching strategies, language selection, compression and so on. Having said that, there are still situations where it might be suitable to use the ArangoDB to deliver HTML pages - static or dynamic. An simple example is the built-in administration interface. You can access it using any modern browser and there is no need for a separate Apache or IIS.

The following sections will explain actions within ArangoDB and show how to define them. The examples start with delivering static HTML pages - even if this is not the primary use-case for actions. The later sections will then show you, how to code some pieces of your business logic and return JSON objects.

The interface is loosely modelled after the JavaScript classes for HTTP request and responses found in node.js and the middleware/routing aspects of connect.js and express.js.

Note that unlike node.js, ArangoDB is multi-threaded and there is no easy way to share state between queries inside the JavaScript engine. If such state information is required, you need to use the database itself.

<a name="1UserManualActionsHelloWorld"></a>

## A Hello World Example

The client API or browser sends a HTTP request to the ArangoDB server and the server returns a HTTP response to the client. A HTTP requests consists of a method, normally <tt>GET</tt> or <tt>POST</tt> when using a browser, and a request path like <tt>/hello/world</tt>. For a real Web server there are a zillion of other thing to consider, we will ignore this for the moment. The HTTP response contains a content type, describing how to interpret the returned data, and the data itself.

In the following example, we want to define action in ArangoDB, so that the server returns the HTML document

<pre> <html>
  <body>
   Hello World
  </body>
 </html>
</pre>

if asked <tt>GET /hello/world</tt>.

The server needs to know what function to call or what document to deliver if it receives a request. This is called routing. All the routing information of ArangoDB is stored in a collection <tt>_routing</tt>. Each entry in this collections describes how to deal with a particular request path.

For the above example, add the following document to the_routing} collection:

<pre> arangosh> db._routing.save({ 
 ........>   path: "/hello/world", 
 ........>   callback: { 
 ........>     contentType: "text/html", 
 ........>     body: "<html><body>Hello World</body></html>" }});
</pre>

In order to activate the new routing, you must either restart the server or call the internal reload function.

<pre> arangosh> require("internal").reloadRouting()
</pre>

Now use the browser and access

<tt>[http://localhost:8529/hello/world](http://localhost:8529/hello/world)</tt>

<a name="1UserManualActionsHelloJson"></a>

## A Hello World Example for JSON

If you change the example slightly, then a JSON object will be delivered.

<pre> arangosh> db._routing.save({ 
 ........>   path: "/hello/json", 
 ........>   callback: { 
 ........>     contentType: "application/json", 
 ........>     body: "{ \"hello\" : \"world\" }" }});
 arangosh> require("internal").reloadRouting()
</pre>

Again check with your browser

<tt>[http://localhost:8529/hello/json](http://localhost:8529/hello/json)</tt>

Depending on your browser and installed add-ons you will either see the JSON object or a download dialog. If your browser wants to open an external application to display the JSON object, you can change the <tt>contentType</tt> to <tt>"text/plain"</tt> for the example. This makes it easier to check the example using a browser. Or use <tt>curl</tt> to access the server.

<pre> bash> curl "http://127.0.0.1:8529/hello/json" && echo
 { "hello" : "world" }
</pre>

<a name="1UserManualActionsEcho"></a>

## A Dynamic Example

The above examples deliver static content, which is fine for an example. But the real power of actions lies in dynamic actions which use JavaScript to construct the result.

A very simple example is the function <tt>echoRequest</tt> defined in the module <tt>org/arangodb/actions</tt>.

<pre> function (req, res, next, options) {
   var result;
 
   result = { request: req, options: options };
 
   res.responseCode = exports.HTTP_OK;
   res.contentType = "application/json";
   res.body = JSON.stringify(result);
 }
</pre>

That functions accepts a request and returns this request as JSON object.

It is not possible to store functions directly in the routing table, but you can call functions defined in modules. In the above example the function can be accessed from JavaScript as:

<tt>require("org/arangodb/actions").echoRequest</tt>

You can use it in the routing collection by specifying the name <tt>"org/arangodb/actions/echoRequest"</tt>.

<pre> arangosh> db._routing.save({ 
 ........>   path: "/hello/echo",
 ........>   callback: "org/arangodb/actions/echoRequest" });
</pre>

Reload the routing and check

<tt>[http://127.0.0.1:8529/hello/echo](http://127.0.0.1:8529/hello/echo)</tt>

You should see something like

<pre> {
     "request": {
         "prefix": "/hello/echo",
         "suffix": [
             "hello",
             "echo"
         ],
         "path": "/hello/echo",
         "headers": {
             "accept-encoding": "gzip, deflate",
             "accept-language": "de-de,de;q=0.8,en-us;q=0.5,en;q=0.3",
             "connection": "keep-alive",
             "content-length": "0",
             "host": "localhost:8529",
             "user-agent": "Mozilla/5.0 (X11; Linux x86_64; rv:15.0) Gecko/20100101 Firefox/15.0"
         },
         "requestType": "GET",
         "parameters": { }
     },
     "options": { }
 }
</pre>

Please note that

<pre> arangosh> db._routing.save({ 
 ........>   path: "/hello/echo",
 ........>   callback: "org/arangodb/actions/echoRequest" });
</pre>

is a short-cut for

<pre> arangosh> db._routing.save({ 
 ........>   path: "/hello/echo-long",
 ........>   callback: {
 ........>     for: "org/arangodb/actions",
 ........>     do: "echoRequest" }});
</pre>

The verbose form allows you to pass options to the called function:

<pre> arangosh> a = db._routing.firstExample({path: "/hello/echo-long"});
 arangosh> a.callback.options = { option: "my option1" };
 arangosh> db._replace(a, a);
</pre>

You should now see the options in the result.

<pre> {
     "request": {
         "prefix": "/hello/echo-long",
         ...
     },
     "options": {
         "option": "my option1"
     }
 }
</pre>

<a name="1UserManualActionsDYO"></a>

## Define Your Own Callback

You can define your own callbacks by adding a new module to ArangoDB. In order to avoid name clashes modules should be named

<tt>tld/domain/modulename</tt>

where <tt>domain.tld</tt> is your domain name. For development you can store your code in files in the filesystem, see MODULES_PATH and MODULES.

However, when you are finished with the development, you can rollout the module code by storing it inside the <tt>_modules</tt> collection.

Create a file <tt>hello-world.js</tt> with the following content:

<pre> var actions = require("org/arangodb/actions");
 
 exports.helloWorld = function (req, res) {
   res.contentType = "text/html";
   res.responseCode = actions.HTTP_OK;
   res.body = "<html><body>Hello World!</body></html>";
 };
</pre>

Load this file as new module <tt>de/celler/hello-world</tt> into the database

<pre> arangosh> require("internal").defineModule("de/celler/hello-world", "hello-world.js");
</pre>

Define a corresponding routing

<pre> arangosh> db._routing.save({ 
 ........>   path: "/my/echo",
 ........>   callback: "de/celler/hello-world/helloWorld" });
 arangosh> require("internal").reloadRouting()
</pre>

and check it

<tt>[http://localhost:8529/my/echo](http://localhost:8529/my/echo)</tt>

<a name="1UserManualActionsAdvanced"></a>

## Advanced Usages

For detailed information see the reference manual.

<a name="1UserManualActionsAdvancedPrefix"></a>

### Using Prefixes

All the above definitions require an exact match. If you set the <tt>prefix</tt> attribute to <tt>true</tt>, additional paths are ignored and the URL also results in a match.

<pre> arangosh> db._routing.save({ 
 ........>   path: "/hello",
 ........>   prefix: true,
 ........>   callback: "org/arangodb/actions/echoRequest" });
</pre>

Now try

<tt>[http://localhost:8529/hello/this/is/ignored/but/available/in/path](http://localhost:8529/hello/this/is/ignored/but/available/in/path)</tt>

The complete path is available in the <tt>path</tt> attribute, while the matched prefix is available in the <tt>prefix</tt> attribute.

<pre> {
     "request": {
         "prefix": "/hello",
         "path": "/hello/this/is/ignored/but/available/in/path",
         ...
     },
     "options": { }
 }
</pre>

<a name="1UserManualActionsAdvancedMiddleware"></a>

### Writing Middleware

Assume, you want to log every request. In this case you can easily define an action for the whole url-space <tt>/</tt>. This action simply logs the requests, calls the next in line, and logs the response.

<pre> exports.logRequest = function (req, res, next, options) {
   console.log("received request: %s", JSON.stringify(req));
   next();
   console.log("produced response: %s", JSON.stringify(res));
 };
</pre>

This functions is available as <tt>org/arangodb/actions/logRequest</tt>. You need to tell ArangoDB that it is should use a prefix match and that the shortest match should win in this case:

<pre> arangosh> db._routing.save({ 
 ........>   path: "/",
 ........>   topdown: true,
 ........>   prefix: true,
 ........>   callback: "org/arangodb/actions/logRequest" });
</pre>

<a name="1UserManualActionsAdvancedeRedirect"></a>

### Redirects

Use the following for a permanent redirect:

<pre> arangosh> db._routing.save({ 
 ........>   path: "/",
 ........>   topdown: true,
 ........>   prefix: true,
 ........>   callback: { redirect: "http://somewhere.else.org/hallo" });
</pre> 


