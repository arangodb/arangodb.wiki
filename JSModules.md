# JavaScript Modules

The ArangoDB uses a [CommonJS](http://wiki.commonjs.org/wiki/Modules) compatible module concept. You can use the function  XMLMISSING require XMLMISSING  in order to load a module.  XMLMISSING require XMLMISSING  returns the exported variables and functions of the module. You can use the option  XMLMISSING  to specify the location of the JavaScript files.

<hr>

 <ol><li><a href="JSModules#wiki-1JSModulesRequire">require</a> </li></ol>


 <hr>



<a name="1JSModulesRequire"></a>
 XMLMISSING require( XMLMISSING path XMLMISSING ) XMLMISSING 

 XMLMISSING require XMLMISSING  checks if the file specified by  XMLMISSING path XMLMISSING  has already been loaded. If not, the content of the file is executed in a new context. Within the context you can use the global variable <tt>exports</tt> in order to export variables and functions. This variable is returned by  XMLMISSING require XMLMISSING .

Assume that your module file is <tt>test1.js</tt> and contains

    exports.func1 = function() {
      print("1");
    };
    
    exports.const1 = 1;


Then you can use  XMLMISSING require XMLMISSING  to load the file and access the exports.

    > ./arangod --shell --startup.modules-path "/tmp/path1;/tmp/path2" /tmp/vocbase
    ArangoDB shell [V8 version 3.6.5.1, DB version 1 (9727)]
    
    arango> var test1 = require("test1");
    
    arango> test1.const1;
    1
    
    arango> test1.func1();
    1


 XMLMISSING require XMLMISSING  follows the specification [Modules/1.1.1](http://wiki.commonjs.org/wiki/Modules/1.1.1). 

 


