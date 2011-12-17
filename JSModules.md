# JavaScript Modules

<ol><li>
Modules
<ol><li>
<a href="JSModules#wiki-1JSModulesRequire">require</a>
</li></ol>
</li><li>
Internal Functions
<ol><li>
<a href="JSModules#wiki-1JSModulesExecute">sys.execute</a>
</li><li>
<a href="JSModules#wiki-1JSModulesLoad">sys.load</a>
</li><li>
<a href="JSModules#wiki-1JSModulesRead">sys.read</a>
</li></ol>
</li></ol>



<hr>



The AvocadoDB uses a [CommonJS](http://wiki.commonjs.org/wiki/Modules)
compatible module concept. You can use the function <tt>require</tt> in
order to load a module. <tt>require</tt> returns the exported variables
and functions of the module. You can use the option
<tt>startup.modules-path</tt> to specify the location of the JavaScript
files.

## Modules

<a name="1JSModulesRequire"></a> <b>require(<em>path</em>)</b>

<tt>require</tt> checks if the file specified by <em>path</em> has
already been loaded. If not, the content of the file is executed in a
new context. Within the context you can use the global variable
<tt>exports</tt> in order to export variables and functions. This
variable is returned by <tt>require</tt>.

Assume that your module file is <tt>test1.js</tt> and contains

    exports.func1 = function() {
      print("1");
    };

    exports.const1 = 1;

Then you can use require to load the file and access the exports.

    > ./avocado --shell --startup.modules-path "/tmp/path1;/tmp/path2" /tmp/vocbase
    AvocadoDB shell [V8 version 3.6.5.1, DB version 1 (9727)]

    avocado> var test1 = require("test1");

    avocado> test1.const1;
    1

    avocado> test1.func1();
    1

<tt>require</tt> follows the specification
[Modules/1.1.1](http://wiki.commonjs.org/wiki/Modules/1.1.1).

## Internal Functions

The following functions are used internally to implement the module
loader.

<a name="1JSModulesExecute"></a> <b>sys.execute(<em>script</em>,
<em>sandbox</em>, <em>filename</em>)</b>

Executes the <em>script</em> with the <em>sandbox</em> as context.
Global variables assigned inside the <em>script</em>, will be visible in
the <em>sandbox</em> object after execution. The <em>filename</em> is
used for displaying error messages.

<a name="1JSModulesLoad"></a> <b>sys.load(<em>filename</em>)</b>

Reads in a files and executes the contents in the current context.

<a name="1JSModulesRead"></a> <b>sys.read(<em>filename</em>)</b>

Reads in a files and returns the content as string.
