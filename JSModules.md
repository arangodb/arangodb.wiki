# JavaScript Modules

 prev | <a href="RefManual">home</a> | <a href="JSModuleConsole">next</a> 
<ul><li><a href="JSModules">JavaScript Modules</a>
<ul><li><a href="JSModules#wiki-1JSModulesIntro">Introduction to Javascript Modules</a>
<ul><li><a href="JSModules#wiki-1JSModulesRequire">require</a></li>
</ul>
</li>
<li><a href="JSModules#wiki-1JSModulesPath">Modules Path versus Modules Collection</a>
<ul><li><a href="JSModules#wiki-1JSModulesNormalization">Path Normalization</a></li>
<li><a href="JSModules#wiki-1JSModulesCache">Modules Cache</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1JSModulesIntro"></a>

## Introduction to Javascript Modules

The ArangoDB uses a <a href="http://wiki.commonjs.org/wiki/Modules">CommonJS</a> compatible module concept. You can use the function  <tt>require</tt> in order to load a module.  <tt>require</tt> returns the exported variables and functions of the module. You can use the option  <tt>startup.modules-path</tt> to specify the location of the JavaScript files.

<a name="1JSModulesRequire"></a>
 <tt>require(<tt>path</tt>) </tt>

 <tt>require</tt> checks if the file specified by  <tt>path</tt> has already been loaded. If not, the content of the file is executed in a new context. Within the context you can use the global variable <tt>exports</tt> in order to export variables and functions. This variable is returned by  <tt>require</tt>.

Assume that your module file is <tt>test1.js</tt> and contains



    exports.func1 = function() {
      print("1");
    };
    
    exports.const1 = 1;


Then you can use  <tt>require</tt> to load the file and access the exports.



    > ./arangod --shell --startup.modules-path "/tmp/path1;/tmp/path2" /tmp/vocbase
    ArangoDB shell [V8 version 3.6.5.1, DB version 1 (9727)]
    
    arango> var test1 = require("test1");
    
    arango> test1.const1;
    1
    
    arango> test1.func1();
    1


 <tt>require</tt> follows the specification <a href="http://wiki.commonjs.org/wiki/Modules/1.1.1">Modules/1.1.1</a>. 



<a name="1JSModulesPath"></a>

## Modules Path versus Modules Collection

ArangoDB comes with predefined modules defined in the file-system under the path specified by  <tt>startup.modules-path</tt>. In a standard installation this point to the system share directory. Even if you are an administrator of ArangoDB you might not have write permissions to this location. On the other hand, in order to deploy some extension for ArangoDB, you might need to install additional JavaScript modules. This would require you to become root and copy the files into the share directory. In order to easy the deployment of extensions, ArangoDB uses a second mechanism to look up JavaScript modules.

JavaScript for extension can either be stored in the filesystem as regular file or in the database collection <tt>_modules</tt>.

Given the directory paths 

    /usr/share/arangodb/A;/usr/share/arangodb/B


for  <tt>startup.modules-path</tt>. If you execute 

    require("com/example/extension")


then ArangoDB will try to locate the corresponding JavaScript as file as follows


<ul><li>There is a cache for the results of previous <tt>require</tt> calls. First of all ArangoDB checks if <tt>com/example/extension</tt> is already in the modules cache. If it is, the export object for this module is returned. No further JavaScript is executed.</li>
</ul>



<ul><li>ArangoDB will then check, if there is a file called/usr/share/arangodb/A/com/example/extension.jsIf such a file exists, it is executed in a new module context and the value of <tt>exports</tt> object is returned. This value is also stored in the module cache.</li>
</ul>



<ul><li>Next the file/usr/share/arangodb/B/com/example/extension.jsis checked.</li>
</ul>



<ul><li>If no file can be found, ArangoDB will check if the collection <tt>modules</tt> contains a document of the form 

    {
      path: "com/example/extension",
      content: "...."
    }
If such a document exists, then the value of the <tt>content</tt> attribute must contain the JavaScript code of the module. This string is executed in a new module context and the value of <tt>exports</tt> object is returned. This value is also stored in the module cache.</li>
</ul>


<a name="1JSModulesNormalization"></a>

### Path Normalization

If you <tt>require</tt> a module, the path is normalized according the CommonJS rules and an absolute path is used to look up the module. However, the leading <tt>/</tt> is omitted. Therefore, you should always use absolute paths without a leading <tt>/</tt> when storing modules in the <tt>_modules</tt> collection.

For example, if you execute 

    require("./lib/../extra/world");


within a module <tt>com/example</tt> the path used for look-up will be 

    com/example/extra/world


<a name="1JSModulesCache"></a>

### Modules Cache

As <tt>require</tt> uses a module cache to store the exports objects of the required modules, changing the design documents for the modules in the <tt>_modules</tt> collection might have no effect at all.

You need to clear the cache, when manually changing documents in the <tt>_modules</tt> collection. 

    arangosh> require("internal").flushServerModules()


This initiate a flush of the modules in the ArangoDB <em>server</em> process.

Please note, that the ArangoDB JavaScript shell uses the same mechanism as the server to locate JavaScript modules. But the do not share the same module cache. If you flush the server cache, this will not flush the shell cache - and vice versa.

In order to flush the modules cache of the JavaScript shell, you should use 

    arangosh> require("internal").flushModuleCache()__~3__ 


