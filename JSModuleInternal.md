# Module "internal"

The following functions are used internally.

<hr>

<ol><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalExecute">internal.execute</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLoad">internal.load</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.log</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.logLevel</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalOutput">internal.output</a>
</li><li>
internal.processStat
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalRead">internal.read</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalSPrintF">internal.sprintf</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalTime">internal.time</a>
</li></ol>


<ol><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalExecute">internal.execute</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLoad">internal.load</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.log</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.logLevel</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalRead">internal.read</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalSPrintF">internal.sprintf</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalTime">internal.time</a>
</li></ol>



<hr>



<a name="1JSModuleInternalExecute"></a>
<b>internal.execute(<em>script</em>, <em>sandbox</em>,
<em>filename</em>)</b>

Executes the <em>script</em> with the <em>sandbox</em> as context.
Global variables assigned inside the <em>script</em>, will be visible in
the <em>sandbox</em> object after execution. The <em>filename</em> is
used for displaying error messages.

If <em>sandbox</em> is undefined, then <tt>execute</tt> uses the current
context.

<a name="1JSModuleInternalLoad"></a>
<b>internal.load(<em>filename</em>)</b>

Reads in a files and executes the contents in the current context.

<a name="1JSModuleInternalLog"></a> <b>internal.log(<em>level</em>,
<em>message</em>)</b>

Logs the <em>message</em> at the given log <em>level</em>.

Valid log-level are:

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





<a name="1JSModuleInternalLogLevel"></a> <b>internal.logLevel()</b>

Returns the current log-level as string.

    avocado> logLevel();
    "info"

<b>internal.logLevel(<em>level</em>)</b>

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

<a name="1JSModuleInternalOutput"></a>
<b>internal.output(<em>string1</em>, <em>string2</em>, <em>string3</em>,
...)</b>

Outputs the arguments to standard output.

    avocado> output("Hallo", " ", "World", "\\n");
    Hallo World

<a name="1JSModuleInternalRead"></a>
<b>internal.read(<em>filename</em>)</b>

Reads in a files and returns the content as string.

<a name="1JSModuleInternalSPrintF"></a>
<b>internal.sprintf(<em>format</em>, <em>argument1</em>, ...)</b>

Formats the arguments according to the format string <em>format</em>.

<a name="1JSModuleInternalTime"></a> <b>internal.time()</b>

Returns the current time in seconds.

    avocado> time();
    1320574890.733971

    avocado> time();
    1320574901.318164

The following functions are used internally.

<hr>

<ol><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalExecute">internal.execute</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLoad">internal.load</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.log</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.logLevel</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalOutput">internal.output</a>
</li><li>
internal.processStat
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalRead">internal.read</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalSPrintF">internal.sprintf</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalTime">internal.time</a>
</li></ol>


<ol><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalExecute">internal.execute</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLoad">internal.load</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.log</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.logLevel</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalRead">internal.read</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalSPrintF">internal.sprintf</a>
</li><li>
<a href="JSModuleInternal#wiki-1JSModuleInternalTime">internal.time</a>
</li></ol>



<hr>



<a name="1JSModuleInternalExecute"></a>
<b>internal.execute(<em>script</em>, <em>sandbox</em>,
<em>filename</em>)</b>

Executes the <em>script</em> with the <em>sandbox</em> as context.
Global variables assigned inside the <em>script</em>, will be visible in
the <em>sandbox</em> object after execution. The <em>filename</em> is
used for displaying error messages.

If <em>sandbox</em> is undefined, then <tt>execute</tt> uses the current
context.

<a name="1JSModuleInternalLoad"></a>
<b>internal.load(<em>filename</em>)</b>

Reads in a files and executes the contents in the current context.

<a name="1JSModuleInternalLog"></a> <b>internal.log(<em>level</em>,
<em>message</em>)</b>

Logs the <em>message</em> at the given log <em>level</em>.

Valid log-level are:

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





<a name="1JSModuleInternalLogLevel"></a> <b>internal.logLevel()</b>

Returns the current log-level as string.

    avocado> logLevel();
    "info"

<b>internal.logLevel(<em>level</em>)</b>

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

<a name="1JSModuleInternalRead"></a>
<b>internal.read(<em>filename</em>)</b>

Reads in a files and returns the content as string.

<a name="1JSModuleInternalSPrintF"></a>
<b>internal.sprintf(<em>format</em>, <em>argument1</em>, ...)</b>

Formats the arguments according to the format string <em>format</em>.

<a name="1JSModuleInternalTime"></a> <b>internal.time()</b>

Returns the current time in seconds.

    avocado> time();
    1320574890.733971

    avocado> time();
    1320574901.318164
