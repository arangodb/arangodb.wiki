# Module "sys"

<ol><li>
<a href="JSModuleSys#wiki-1JSModulesExecute">sys.execute</a>
</li><li>
<a href="JSModuleSys#wiki-1JSModulesLoad">sys.load</a>
</li><li>
<a href="JSModuleSys#wiki-1JSModulesLogLevel">sys.logLevel</a>
</li><li>
<a href="JSModuleSys#wiki-1JSModulesRead">sys.read</a>
</li><li>
<a href="JSModuleSys#wiki-1JSModulesSPrintF">sys.sprintf</a>
</li><li>
<a href="JSModuleSys#wiki-1JSModulesTime">sys.time</a>
</li></ol>



<hr>



The following functions are used internally.

<a name="1JSModulesExecute"></a> <b>sys.execute(<em>script</em>,
<em>sandbox</em>, <em>filename</em>)</b>

Executes the <em>script</em> with the <em>sandbox</em> as context.
Global variables assigned inside the <em>script</em>, will be visible in
the <em>sandbox</em> object after execution. The <em>filename</em> is
used for displaying error messages.

<a name="1JSModulesLoad"></a> <b>sys.load(<em>filename</em>)</b>

Reads in a files and executes the contents in the current context.

<a name="1JSModulesLogLevel"></a> <b>sys.logLevel()</b>

Returns the current log-level as string.

    avocado> logLevel();
    "info"

<b>sys.logLevel(<em>level</em>)</b>

Changes the current log-level. Valid log-level are:

<ul><li>
fatal
</li><li>
error
</li><li>
warning
</li><li>
info
</li><li>
debug
</li><li>
trace
</li></ul>


    avocado> logLevel("debug");
    "debug"

<a name="1JSModulesRead"></a> <b>sys.read(<em>filename</em>)</b>

Reads in a files and returns the content as string.

<a name="1JSModulesSPrintF"></a> <b>sys.sprintf(<em>format</em>,
<em>argument1</em>, ...)</b>

Formats the arguments according to the format string <em>format</em>.

<a name="1JSModulesTime"></a> <b>sys.time()</b>

Returns the current time in seconds.

    avocado> time();
    1320574890.733971

    avocado> time();
    1320574901.318164
