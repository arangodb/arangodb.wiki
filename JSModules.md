# JavaScript Modules

The AvocadoDB uses a [CommonJS](http://wiki.commonjs.org/wiki/Modules)
compatible module concept. You can use the function <tt>require</tt> in
order to load a module. <tt>require</tt> returns the exported variables
and functions of the module. You can use the option
<tt>startup.search-path</tt> to specify the location of the JavaScript
files.

## Modules

top-level require

<b>require(<em>path</em>)</b>

Require checks if the file specified by <em>path</em> has already been
loaded. If not, the content of the file is executed in a new context.
Within the context you can use the global variable <tt>exports</tt> in
order to export variables and functions. This variable is returned by
<tt>require</tt>.

Assume that your module file is <tt>test1.js</tt> and contains

Then you can use require to load the file and access the exports.

## Internal Functions

The following functions are used internally to implement the module
loader.

<b>execute(<em>script</em>, <em>sandbox</em>, <em>filename</em>)</b>

Executes the <em>script</em> with the <em>sandbox</em> as context.
Global variables assigned inside the <em>script</em>, will be visible in
the <em>sandbox</em> object after execution. The <em>filename</em> is
used for displaying error messages.

<b>load(<em>filename</em>)</b>

Reads in a files and executes the contents in the current context.

<b>read(<em>filename</em>)</b>

Reads in a files and returns the content as string.
