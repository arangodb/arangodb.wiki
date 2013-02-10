# JavaScript Modules




<ul><li><a href="JSModules#wiki-1JSModulesIntro">Javascript Modules </a>
<ul><li><a href="JSModules#wiki-1JSModulesRequire">require</a> </li>
</ul>
</li>
</ul>


 

<a name="1JSModulesIntro"></a>

## Javascript Modules 

The ArangoDB uses a <a href="http://wiki.commonjs.org/wiki/Modules">CommonJS</a> compatible module concept. You can use the function <tt>require</tt> in order to load a module. <tt>require</tt> returns the exported variables and functions of the module. You can use the option <tt>startup.modules-path</tt> to specify the location of the JavaScript files.

<a name="1JSModulesRequire"></a>


 <tt>require(<tt>path</tt>) </tt>

 <tt>require</tt> checks if the file specified by <tt>path</tt> has already been loaded. If not, the content of the file is executed in a new context. Within the context you can use the global variable <tt>exports</tt> in order to export variables and functions. This variable is returned by  <tt>require</tt>.

Assume that your module file is <tt>test1.js</tt> and contains



    exports.func1 = function() {
      print("1");
    };
    
    exports.const1 = 1;


Then you can use <tt>require</tt> to load the file and access the exports.



    > ./arangod --shell --startup.modules-path "/tmp/path1;/tmp/path2" /tmp/vocbase
    ArangoDB shell [V8 version 3.6.5.1, DB version 1 (9727)]
    
    arango> var test1 = require("test1");
    
    arango> test1.const1;
    1
    
    arango> test1.func1();
    1


 <tt>require</tt> follows the specification <a href="http://wiki.commonjs.org/wiki/Modules/1.1.1">Modules/1.1.1</a>. 


