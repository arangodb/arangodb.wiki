# Module "console"

 <a href="JSModules">prev</a> | <a href="RefManual">home</a> | <a href="JSModuleFs">next</a> 
<ul><li><a href="JSModuleConsole">Module "console"</a>
<ul><li><a href="JSModuleConsole#wiki-1JSModuleConsoleIntro">Console Module</a>
<ul><li><a href="JSModuleConsole#wiki-1JSModuleConsoleAssert">console.assert</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleDebug">console.debug</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleDir">console.dir</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleError">console.error</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleGetline">console.getline</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleGroup">console.group</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleGroupEnd">console.groupEnd</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleInfo">console.info</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleLog">console.log</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleTime">console.time</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleTimeEnd">console.timeEnd</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleTrace">console.timeEnd</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleWarn">console.warn</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1JSModuleConsoleIntro"></a>

## Console Module

The implementation follows the CommonJS specification <a href="http://wiki.commonjs.org/wiki/Console">Console</a>.

<a name="1JSModuleConsoleAssert"></a>

### console.assert

 <tt>console.assert(<tt>expression</tt>,  <tt>format</tt>,  <tt>argument1</tt>, ...) </tt>

Tests that an expression is <tt>true</tt>. If not, logs a message and throws an exception.

<a name="1JSModuleConsoleDebug"></a>

### console.debug

 <tt>console.debug(<tt>format</tt>,  <tt>argument1</tt>, ...) </tt>

Formats the arguments according to  <tt>format</tt> and logs the result as debug message.

String substitution patterns, which can be used in  <tt>format</tt>.


<ul><li><tt>%s</tt> string</li>
<li><tt>%d</tt>, <tt>%i</tt> integer</li>
<li><tt>%f</tt> floating point number</li>
<li><tt>%o</tt> object hyperlink</li>
</ul>


<a name="1JSModuleConsoleDir"></a>

### console.dir

 <tt>console.dir(<tt>object</tt>) </tt>

Logs a static / interactive listing of all properties of the object.

<a name="1JSModuleConsoleError"></a>

### console.error

 <tt>console.error(<tt>format</tt>,  <tt>argument1</tt>, ...) </tt>

Formats the arguments according to  <tt>format</tt> and logs the result as error message.

<a name="1JSModuleConsoleGetline"></a>

### console.getline

 <tt>console.getline()</tt>

Reads in a line from the console and returns it as string.

<a name="1JSModuleConsoleGroup"></a>

### console.group

 <tt>console.group(<tt>format</tt>,  <tt>argument1</tt>, ...) </tt>

Formats the arguments according to  <tt>format</tt> and logs the result as log message. Opens a nested block to indent all future messages sent. Call  <tt>groupEnd</tt> to close the block. Representation of block is up to the platform, it can be an interactive block or just a set of indented sub messages.

<a name="1JSModuleConsoleGroupEnd"></a>

### console.groupEnd

 <tt>console.groupEnd()</tt>

Closes the most recently opened block created by a call to  <tt>group</tt>.

<a name="1JSModuleConsoleInfo"></a>

### console.info

 <tt>console.info(<tt>format</tt>,  <tt>argument1</tt>, ...) </tt>

Formats the arguments according to  <tt>format</tt> and logs the result as info message.

<a name="1JSModuleConsoleLog"></a>

### console.log

 <tt>console.log(<tt>format</tt>,  <tt>argument1</tt>, ...) </tt>

Formats the arguments according to  <tt>format</tt> and logs the result as log message.

<a name="1JSModuleConsoleTime"></a>

### console.time

 <tt>console.time(<tt>name</tt>) </tt>

Creates a new timer under the given name. Call  <tt>timeEnd</tt> with the same name to stop the timer and log the time elapsed.

<a name="1JSModuleConsoleTimeEnd"></a>

### console.timeEnd

 <tt>console.timeEnd(<tt>name</tt>) </tt>

Stops a timer created by a call to  <tt>time</tt> and logs the time elapsed.

<a name="1JSModuleConsoleTrace"></a>

### console.timeEnd

 <tt>console.trace()</tt>

Logs a static stack trace of JavaScript execution at the point where it is called.

<a name="1JSModuleConsoleWarn"></a>

### console.warn

 <tt>console.warn(<tt>format</tt>,  <tt>argument1</tt>, ...) </tt>

Formats the arguments according to  <tt>format</tt> and logs the result as warn message. 


