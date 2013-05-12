# Foxx

# Foxx: Build APIs and simple web applications in ArangoDB




Foxx is an easy way to create APIs and simple web applications from within <b>ArangoDB</b>. It is inspired by Sinatra, the classy Ruby web framework. If FoxxApplication is Sinatra, <a href="http://www.arangodb.org/manuals/current/UserManualActions.html">ArangoDB Actions</a> are the corresponding <tt>Rack</tt>. They provide all the HTTP goodness.

So let's get started, shall we?

An application build with Foxx is written in JavaScript and deployed to ArangoDB directly. ArangoDB serves this application, you do not need a separate application server.

So given you want to build an application that sends a plain-text response "Worked!" for all requests to <tt>/my/wiese</tt>. How would you achieve that with Foxx?

First, create a directory <tt>my_app</tt> and save a file called <tt>app.js</tt> in this directory. Write the following content to this file: 

    var Foxx = require("org/arangodb/foxx");
    
    var app = new Foxx.Application();
    
    app.get("/wiese", function(req, res) {
      res.set("Content-Type", "text/plain");
      res.body = "Worked!"
    });
    
    app.start(applicationContext);


This is your application. Now we need to mount it to the path <tt>/my</tt>. In order to achieve that, we create a file called <tt>manifest.json</tt> in our <tt>my_app</tt> directory with the following content: 

    {
      "name": "my_app",
      "version": "0.0.1",
      "apps": {
        "/": "app.js"
      }
    }


You <b>must</b> specify a name and a version number for your application, otherwise it won't be loaded into ArangoDB.

Now your application is done. Start ArangoDB as follows: 

    $ arangod --javascript.dev-app-path my_app /tmp/fancy_db


To include it to the list of apps running on your ArangoDB instance, start the ArangoDB shell and add your new application: 

    $ arangosh
    arangosh> aal = require('org/arangodb/aal');
    arangosh> aal.installDevApp('my_app', '/my');


Now point your browser to <tt><a href="http://localhost:8529/my/wiese">http://localhost:8529/my/wiese</a></tt> and you should see "Worked!". After this short overview, let's get into the details.

## Details on Foxx.Application




#### new Foxx.Application




This creates a new Application. It takes two optional arguments as displayed above:
<ul><li><b>The URL Prefix:</b> All routes you define within will be prefixed with it</li>
<li><b>The Template Collection:</b> More information in the template section</li>
</ul>




<pre>app = new Application({
  urlPrefix: "/wiese",
  templateCollection: "my_templates"
});
</pre> 

#### Foxx.Application::start




Sometimes it is a good idea to actually start the application you wrote. If this precious moment has arrived, you should use this function. You have to provide the start function with the <tt>applicationContext</tt> variable. 

#### Foxx.Application::requires




Using the base paths defined in the manifest file, you can require modules that you need in this FoxxApplication. So for example: 

    app.requires = {
      "schafspelz": "wolf"
    };


This will require the file <tt>wolf.js</tt> in the libs folder you have defined and make the module available via the variable <tt>schafspelz</tt> in your FoxxApplication definitions: 

    app.get("/bark", function (req, res) {
      schafspelz.bark();
    });


<em>Please note that you cannot use the normal require syntax in a <tt>FoxxApplication</tt>, because it's a special DSL and not a normal JavaScript file.</em>

#### Foxx.Application::registerRepository




Use this method to register a repository and a corresponding model. They can then be used in your handlers via <tt>repository.name</tt> where name is the registered name. A repository is a module that gets data from the database or saves data to it. A model is a representation of data which will be used by the repository. 

    Foxx = require("org/arangodb/foxx");
    
    app = new Foxx.Application({});
    
    app.registerRepository("todos", {
      model: "models/todos",
      repository: "repositories/todos"
    });


If you do not give a repository, it will default to the <tt>Foxx.Repository</tt>. If you need more than the methods provided by it, you must give the path (relative to your lib directory) to your repository module there. Then you can extend the Foxx.Repository prototype and add your own methods.

If you do not give a model, it will default to the <tt>Foxx.Model</tt>. If you need more than the methods provided by it, you must give the path (relative to your lib directory) to your model module there. Then you can extend the Foxx.Model prototype and add your own methods.

If you don't need either of those, you don't need to give an empty object. You can then just call: 

    app.registerRepository("todos");


### Handling Requests




If you do not redefine it, all requests that go to the root of your application will be redirected to <tt>index.html</tt>.

#### Foxx.Application::head




This handles requests from the HTTP verb <tt>head</tt>. As with all other requests you can give an option as the third argument, or leave it blank. You have to give a function as the last argument however. It will get a request and response object as its arguments 

#### Foxx.Application::get




This handles requests from the HTTP verb <tt>get</tt>. See above for the arguments you can give. An example:



<pre>app.get('/gaense/stall', function (req, res) {
  // Take this request and deal with it!
});
</pre> 

#### Foxx.Application::post




This handles requests from the HTTP verb <tt>post</tt>. See above for the arguments you can give. An example:



<pre>app.post('/gaense/stall', function (req, res) {
  // Take this request and deal with it!
});
</pre> 

#### Foxx.Application::put




This handles requests from the HTTP verb <tt>put</tt>. See above for the arguments you can give. An example:



<pre>app.put('/gaense/stall', function (req, res) {
  // Take this request and deal with it!
});
</pre> 

#### Foxx.Application::patch




This handles requests from the HTTP verb <tt>patch</tt>. See above for the arguments you can give. An example:



<pre>app.patch('/gaense/stall', function (req, res) {
  // Take this request and deal with it!
});
</pre> 

#### Foxx.Application::delete




This handles requests from the HTTP verb <tt>delete</tt>. See above for the arguments you can give. <b>A word of warning:</b> Do not forget that <tt>delete</tt> is a reserved word in JavaScript and therefore needs to be called as app['delete']. There is also an alias <tt>del</tt> for this very reason.



<pre>app['delete']('/gaense/stall', function (req, res) {
  // Take this request and deal with it!
});

app.del('/gaense/stall', function (req, res) {
  // Take this request and deal with it!
});
</pre> 

### Documenting and Constraining the Routes




If you define a route like described above, you have the option to match parts of the URL to variables. If you for example define a route <tt>/animals/:animal</tt> and the URL <tt>animals/foxx</tt> is requested it is matched by this rule. You can then get the value of this variable (in this case "foxx") by calling <tt>request.params("animal")</tt>.

Furthermore you can describe your API by chaining the following methods onto your path definition. With the provided information, Foxx will generate a nice documentation for you. Some of the methods additionally will check certain properties of the request.

#### Describing a pathParam




Describe a Path Paramter: If you defined a route "/foxx/:id", you can constrain which format the id can have by giving a type. We currently support the following types:


<ul><li>int</li>
<li>string</li>
</ul>


You can also provide a description of this parameter.



<pre>app.get("/foxx/:id", function {
  // Do something
}).pathParam("id", {
  description: "Id of the Foxx",
  dataType: "int"
});
</pre> 

#### Describing a queryParam




Describe a Query Parameter: If you defined a route "/foxx", you can constrain which format a query parameter (<tt>/foxx?a=12</tt>) can have by giving it a type. We currently support the following types:


<ul><li>int</li>
<li>string</li>
</ul>


You can also provide a description of this parameter, if it is required and if you can provide the parameter multiple times.



<pre>app.get("/foxx", function {
  // Do something
}).queryParam("id", {
  description: "Id of the Foxx",
  dataType: "int",
  required: true,
  allowMultiple: false
});
</pre> 

#### Documenting the nickname of a route




Set the nickname for this route in the documentation 

#### Documenting the summary of a route




Set the summary for this route in the documentation Can't be longer than 60 characters 

#### Documenting the notes of a route




Set the notes for this route in the documentation 

#### Documenting the error response of a route




Document the error response for a given error code with a reason for the occurrence. 

### Before and After Hooks




You can use the following two functions to do something before or respectively after the normal routing process is happening. You could use that for logging or to manipulate the request or response (translate it to a certain format for example).

#### Foxx.Application::before




The before function takes a path on which it should watch and a function that it should execute before the routing takes place. If you do omit the path, the function will be executed before each request, no matter the path. Your function gets a Request and a Response object. An example:



<pre>app.before('/high/way', function(req, res) {
  //Do some crazy request logging
});
</pre> 

#### Foxx.Application::after




This works pretty similar to the before function. But it acts after the execution of the handlers (Big surprise, I suppose).

An example:



<pre>app.after('/high/way', function(req, res) {
  //Do some crazy response logging
});
</pre> 

### More functionality




#### Foxx.Application::helper




If you want to use a function inside your templates, the ViewHelpers will come to rescue you. Define them on your app like in the example.

Then you can just call this function in your template's JavaScript blocks.



<pre>app.helper("link_to", function (identifier) {
  return urlRepository[identifier];
});
</pre> 

#### Foxx.Application::accepts




Shortform for using the FormatMiddleware More information about the FormatMiddleware in the corresponding section. This is a shortcut to add the middleware to your application:



<pre>app.accepts(["json"], "json");
</pre> 

## The Request and Response Objects




When you have created your FoxxApplication you can now define routes on it. You provide each with a function that will handle the request. It gets two arguments (four, to be honest. But the other two are not relevant for now):


<ul><li>The <tt>request</tt> object</li>
<li>The <tt>response</tt> object</li>
</ul>


These objects are provided by the underlying ArangoDB actions and enhanced by the BaseMiddleware provided by Foxx.

### The <tt>request</tt> object




Every request object has the following attributes from the underlying Actions, amongst others:

#### request.path




This is the complete path as supplied by the user as a String.

#### request.body




Get the body of the request 

#### request.params




Get the parameters of the request. This process is two-fold:


<ol><li>If you have defined an URL like <tt>/test/:id</tt> and the user requested <tt>/test/1</tt>, the call <tt>params("id")</tt> will return <tt>1</tt>.</li>
<li>If you have defined an URL like <tt>/test</tt> and the user gives a query component, the query parameters will also be returned. So for example if the user requested <tt>/test?a=2</tt>, the call <tt>params("a")</tt> will return <tt>2</tt>. </li>
</ol>


### The <tt>response</tt> object




Every response object has the following attributes from the underlying Actions:

#### request.body




You provide your response body as a String here.

#### request.status




Set the status code of your response, for example:



<pre>response.status(404);
</pre> 

#### request.set




Set a header attribute, for example:



<pre>response.set("Content-Length", 123);
response.set("Content-Type", "text/plain");

// or alternatively:

response.set({
  "Content-Length": "123",
  "Content-Type": "text/plain"
});
</pre> 

#### request.json




Set the content type to JSON and the body to the JSON encoded object you provided.



<pre>response.json({'born': 'December 12, 1915'});
</pre> 

#### request.render




If you initialize your Application with a <tt>templateCollection</tt>, you're in luck now. It expects documents in the following form in this collection: 

    {
      path: "high/way",
      content: "hello <%= username %>",
      contentType: "text/plain",
      templateLanguage: "underscore"
    }


The <tt>content</tt> is the string that will be rendered by the template processor. The <tt>contentType</tt> is the type of content that results from this call. And with the <tt>templateLanguage</tt> you can choose your template processor. There is only one choice now: <tt>underscore</tt>.

If you call render, Application will look into the this collection and search by the path attribute. It will then render the template with the given data:

Which would set the body of the response to <tt>hello Application</tt> with the template defined above. It will also set the <tt>contentType</tt> to <tt>text/plain</tt> in this case.

In addition to the attributes you provided, you also have access to all your view helpers. How to define them? Read above in the ViewHelper section.



<pre>response.render("high/way", {username: 'Application'})
</pre> 

## Foxx.Model




Foxx = require("org/arangodb/foxx");

TodoModel = Foxx.Model.extend({ });

exports.model = TodoModel;

The model doesn't know anything about the database. It is just a representation of the data as an JavaScript object. You can add and overwrite the methods of the prototype in your model prototype via the object you give to extend. In your model file, export the model as <tt>model</tt>.

A Foxx Model can be initialized with an object of attributes and their values.

#### Foxx.Model.extend




Extend the Model prototype to add or overwrite methods. 

#### new Foxx.Model




If you initialize a model, you can give it initial data as an object.



<pre>instance = new Model({
  a: 1
});
</pre> 

#### Foxx.Model::get




Get the value of an attribute 

<pre>instance = new Model({
  a: 1
});

instance.get("a");
</pre> 

#### Foxx.Model::set




Set the value of an attribute 

<pre>instance = new Model({
  a: 1
});

instance.set("a", 2);
</pre> 

#### Foxx.Model::has




Returns true if the attribute is set to a non-null or non-undefined value. 

<pre>instance = new Model({
  a: 1
});

instance.has("a"); //=&gt; true
instance.has("b"); //=&gt; false
</pre> 

#### Foxx.Model::attributes




The attributes property is the internal hash containing the model's state.

#### Foxx.Model::toJSON




Return a copy of the model which can be saved into ArangoDB (or send to the client). 

## Foxx.Repository




A repository is a gateway to the database. It gets data from the database, updates it or saves new data. It uses the given model when it returns a model and expects instances of the model for methods like save. In your repository file, export the repository as <tt>repository</tt>.

Foxx = require("org/arangodb/foxx");

TodosRepository = Foxx.Repository.extend({ });

exports.repository = TodosRepository;

#### new Foxx.Repository




Create a new instance of Repository A Foxx Repository is always initialized with the prefix, the collection and the modelPrototype. If you initialize a model, you can give it initial data as an object.



<pre>instance = new Repository(prefix, collection, modelPrototype);
</pre> 

#### Foxx.Repository::collection




The collection object.

#### Foxx.Repository::prefix




The prefix of the application.

#### Foxx.Repository::modelPrototype




The prototype of the according model.

#### Foxx.Repository::save




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::remove




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::replace




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::update




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::removeByExample




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::replaceByExample




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::updateByExample




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::all




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::byExample




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

#### Foxx.Repository::firstExample




<b>Not implemented</b> See the documentation of collection (will be delegated to the collection).

## The Manifest File




In the <tt>manifest.json</tt> you define the components of your application: The content is a JSON object with the following keys:


<ul><li><tt>name</tt>: Name of the application (Meta information)</li>
<li><tt>version</tt>: Current version of the application (Meta information)</li>
<li><tt>description</tt>: A short description of the application (Meta information)</li>
<li><tt>thumbnail</tt>: Path to a thumbnail that represents the application (Meta information)</li>
<li><tt>apps</tt>: Map routes to FoxxApplications</li>
<li><tt>lib</tt>: Base path for all required modules</li>
<li><tt>files</tt>: Deliver files</li>
<li><tt>assets</tt>: Deliver pre-processed files</li>
<li><tt>system</tt>: Mark an application as a system application</li>
<li><tt>setup</tt>: Path to a setup script</li>
<li><tt>teardown</tt>: Path to a teardown script</li>
</ul>


A more complete example for a Manifest file: 

    {
      "name": "my_website",
      "version": "1.2.1",
      "description": "My Website with a blog and a shop",
      "thumnail": "images/website-logo.png",
    
      "apps": {
        "/blog": "apps/blog.js",
        "/shop": "apps/shop.js"
      },
    
      "lib": "lib",
    
      "files": {
        "/images": "images"
      },
    
      "assets": {
        "application.js": {
          "files": [
            "vendor/jquery.js",
            "assets/javascripts/*"
          ]
        }
      },
    
      "setup": "scripts/setup.js",
      "teardown": "scripts/teardown.js"
    }


### <tt>setup</tt> and <tt>teardown</tt>




You can provide a path to a JavaScript file that prepares ArangoDB for your application (or respectively removes it entirely). These scripts have access to <tt>appCollection</tt> and <tt>appCollectionName</tt> just like models. Use the <tt>setup</tt> script to create all collections your application needs and fill them with initial data if you want to. Use the <tt>teardown</tt> script to remove all collections you have created.

### <tt>apps</tt> is an object that matches routes to files:





<ul><li>The <tt>key</tt> is the route you want to mount at</li>
<li>The <tt>value</tt> is the path to the JavaScript file containing the <tt>FoxxApplication</tt> you want to mount</li>
</ul>


You can add multiple applications in one manifest this way.

### The <tt>files</tt>




Deliver all files in a certain folder without modifying them. You can deliver text files as well as binaries: 

    "files": {
      "/images": "images"
    }


### The <tt>assets</tt>




The value for the asset key is an object consisting of paths that are matched to the files they are composed of. Let's take the following example:

"assets": { "application.js": { "files": [ "vendor/jquery.js", "assets/javascripts/*" ] } }

If a request is made to <tt>/application.js</tt> (in development mode), the file array provided will be processed one element at a time. The elements are paths to files (with the option to use wildcards). The files will be concatenated and delivered as a single file.

## Development Mode




If you start ArangoDB with the option <tt>--javascript.dev-app-path</tt> followed by the path to a directory containing a manifest file, you are starting ArangoDB in development mode with the application loaded. This means that on every request:


<ol><li>All routes are dropped</li>
<li>All module caches are flushed</li>
<li>Your manifest file is read</li>
<li>All files in your lib folder are loaded</li>
<li>All <tt>apps</tt> are executed. Each <tt>app.start()</tt> will put the routes in a temporary route object, prefixed with the path given in the manifest</li>
<li>All routes in the temporary route object are stored to the routes</li>
<li>The request will be processed</li>
</ol>


This means that you do not have to restart ArangoDB if you change anything in your app. It is of course not meant for production, because the reloading makes the app relatively slow.

## Deploying on Production




<em>The Production mode is in development right now.</em> We will offer the option to process all assets at once and write the files to disk for production with the option to run <tt>Uglify2.js</tt> and similar tools in order to compress them.

## Optional Functionality: FormatMiddleware




Unlike the <tt>BaseMiddleware</tt> this Middleware is only loaded if you want it. This Middleware gives you Rails-like format handling via the <tt>extension</tt> of the URL or the accept header. Say you request an URL like <tt>/people.json</tt>:

The <tt>FormatMiddleware</tt> will set the format of the request to JSON and then delete the <tt>.json</tt> from the request. You can therefore write handlers that do not take an <tt>extension</tt> into consideration and instead handle the format via a simple String. To determine the format of the request it checks the URL and then the <tt>accept</tt> header. If one of them gives a format or both give the same, the format is set. If the formats are not the same, an error is raised.

Use it by calling: 

    FormatMiddleware = require('foxx').FormatMiddleware;
    app.before("/*", FormatMiddleware.new(['json']));


or the shortcut: 

    app.accepts(['json']);


In both forms you can give a default format as a second parameter, if no format could be determined. If you give no <tt>defaultFormat</tt> this case will be handled as an error. 


