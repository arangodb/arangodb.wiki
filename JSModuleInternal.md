# Module "internal"

The following functions are used internally.

<hr>

 <ol><li><a href="JSModuleInternal#wiki-1JSModuleInternalExecute">internal.execute</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalLoad">internal.load</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalLog">internal.log</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.logLevel</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalOutput">internal.output</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalProcessStat">internal.processStat</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalRead">internal.read</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalSPrintF">internal.sprintf</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalTime">internal.time</a> </li></ol>



 <hr>



<a name="1JSModuleInternalExecute"></a>
 <hr>

<tt>&lt;b>internal.execute(<em>script</em>, <em>sandbox</em>, <em>filename</em>)</b></tt><hr>

 Executes the <em>script</em> with the <em>sandbox</em> as context. Global variables assigned inside the <em>script</em>, will be visible in the <em>sandbox</em> object after execution. The <em>filename</em> is used for displaying error messages.

If <em>sandbox</em> is undefined, then <tt>execute</tt> uses the current context. 


 <hr>



<a name="1JSModuleInternalLoad"></a>
 <hr>

<tt>&lt;b>internal.load(<em>filename</em>)</b></tt><hr>

 Reads in a files and executes the contents in the current context. 


 <hr>



<a name="1JSModuleInternalLog"></a>
 <hr>

<tt>&lt;b>internal.log(<em>level</em>, <em>message</em>)</b></tt><hr>

 Logs the <em>message</em> at the given log <em>level</em>.

Valid log-level are:

<ul><li>fatal</li><li>error</li><li>warning</li><li>info</li><li>debug</li><li>trace </li></ul>



 <hr>



<a name="1JSModuleInternalLogLevel"></a>
 <hr>

<tt>&lt;b>internal.logLevel()</b></tt><hr>

 Returns the current log-level as string.

    arango> logLevel();
    "info"


<hr>

<tt>&lt;b>internal.logLevel(<em>level</em>)</b></tt><hr>

 Changes the current log-level. Valid log-level are:

<ul><li>fatal</li><li>error</li><li>warning</li><li>info</li><li>debug</li><li>trace</li></ul>


    arango> logLevel("debug");
    "debug"
 


 <hr>



<a name="1JSModuleInternalOutput"></a>
 <hr>

<tt>&lt;b>internal.output(<em>string1</em>, <em>string2</em>, <em>string3</em>, ...)</b></tt><hr>

 Outputs the arguments to standard output.

    arango> output("Hallo", " ", "World", "\\n");
    Hallo World
 


 <hr>



<a name="1JSModuleInternalProcessStat"></a>
 <hr>

<tt>&lt;b>internal.processStat()</b></tt><hr>

 Returns information about the current process:

<ul><li>minorPageFaults: The number of minor faults the process has made which have not required loading a memory page from disk.</li></ul>


<ul><li>majorPageFaults: The number of major faults the process has made which have required loading a memory page from disk.</li></ul>


<ul><li>userTime: Amount of time that this process has been scheduled in user mode, measured in clock ticks.</li></ul>


<ul><li>systemTime: Amount of time that this process has been scheduled in kernel mode, measured in clock ticks.</li></ul>


<ul><li>numberThreads: Number of threads in this process.</li></ul>


<ul><li>residentSize: Resident Set Size: number of pages the process has in real memory. This is just the pages which count toward text, data, or stack space. This does not include pages which have not been demand-loaded in, or which are swapped out.</li></ul>


<ul><li>virtualSize: Virtual memory size in bytes.</li></ul>


    arango> require("internal").processStat();
    { minorPageFaults : 2683, \t
      majorPageFaults : 0,
      userTime : 26,
      systemTime : 7,
      numberThreads : 4,
      residentSize : 2288,
      virtualSize : 55861248 }
 


 <hr>



<a name="1JSModuleInternalRead"></a>
 <hr>

<tt>&lt;b>internal.read(<em>filename</em>)</b></tt><hr>

 Reads in a files and returns the content as string. 


 <hr>



<a name="1JSModuleInternalSPrintF"></a>
 <hr>

<tt>&lt;b>internal.sprintf(<em>format</em>, <em>argument1</em>, ...)</b></tt><hr>

 Formats the arguments according to the format string <em>format</em>. 


 <hr>



<a name="1JSModuleInternalTime"></a>
 <hr>

<tt>&lt;b>internal.time()</b></tt><hr>

 Returns the current time in seconds.

    arango> time();
    1320574890.733971
    
    arango> time();
    1320574901.318164
 


 


