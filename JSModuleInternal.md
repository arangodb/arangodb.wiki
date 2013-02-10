# Module "internal"




<ul><li><a href="JSModuleInternal#wiki-1JSModuleInternalIntro">Internal Module </a>
<ul><li><a href="JSModuleInternal#wiki-1JSModuleInternalExecute">internal.execute</a></li>
<li><a href="JSModuleInternal#wiki-1JSModuleInternalLoad">internal.load</a></li>
<li><a href="JSModuleInternal#wiki-1JSModuleInternalLog">internal.log</a></li>
<li><a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.logLevel</a></li>
<li><a href="JSModuleInternal#wiki-1JSModuleInternalOutput">internal.output</a></li>
<li><a href="JSModuleInternal#wiki-1JSModuleInternalProcessStat">internal.processStat</a></li>
<li><a href="JSModuleInternal#wiki-1JSModuleInternalRead">internal.read</a></li>
<li><a href="JSModuleInternal#wiki-1JSModuleInternalSPrintF">internal.sprintf</a></li>
<li><a href="JSModuleInternal#wiki-1JSModuleInternalTime">internal.time</a> </li>
</ul>
</li>
</ul>


 

<a name="1JSModuleInternalIntro"></a>

## Internal Module 

The following functions are used internally.

<a name="1JSModuleInternalExecute"></a>


  internal.execute(  script  ,  sandbox  ,  filename  )  

Executes the  script   with the  sandbox   as context. Global variables assigned inside the  script  , will be visible in the  sandbox   object after execution. The  filename   is used for displaying error messages.

If  sandbox   is undefined, then  execute   uses the current context. 

<a name="1JSModuleInternalLoad"></a>


  internal.load(  filename  )  

Reads in a files and executes the contents in the current context. 

<a name="1JSModuleInternalLog"></a>


  internal.log(  level  ,  message  )  

Logs the  message   at the given log  level  .

Valid log-level are:


<ul><li>fatal</li>
<li>error</li>
<li>warning</li>
<li>info</li>
<li>debug</li>
<li>trace </li>
</ul>


<a name="1JSModuleInternalLogLevel"></a>


  internal.logLevel()  

Returns the current log-level as string.



    arango> logLevel();
    "info"


  internal.logLevel(  level  )  

Changes the current log-level. Valid log-level are:


<ul><li>fatal</li>
<li>error</li>
<li>warning</li>
<li>info</li>
<li>debug</li>
<li>trace</li>
</ul>




    arango> logLevel("debug");
    "debug"
 

<a name="1JSModuleInternalOutput"></a>


  internal.output(  string1  ,  string2  ,  string3  , ...)  

Outputs the arguments to standard output.



    arango> output("Hello", " ", "World", "\\n");
    Hello World
 

<a name="1JSModuleInternalProcessStat"></a>


  internal.processStat()  

Returns information about the current process:


<ul><li>minorPageFaults: The number of minor faults the process has made which have not required loading a memory page from disk.</li>
</ul>



<ul><li>majorPageFaults: The number of major faults the process has made which have required loading a memory page from disk.</li>
</ul>



<ul><li>userTime: Amount of time that this process has been scheduled in user mode, measured in clock ticks.</li>
</ul>



<ul><li>systemTime: Amount of time that this process has been scheduled in kernel mode, measured in clock ticks.</li>
</ul>



<ul><li>numberThreads: Number of threads in this process.</li>
</ul>



<ul><li>residentSize: Resident Set Size: number of pages the process has in real memory. This is just the pages which count toward text, data, or stack space. This does not include pages which have not been demand-loaded in, or which are swapped out.</li>
</ul>



<ul><li>virtualSize: Virtual memory size in bytes.</li>
</ul>




    arango> require("internal").processStat();
    { minorPageFaults : 2683, \t
      majorPageFaults : 0,
      userTime : 26,
      systemTime : 7,
      numberThreads : 4,
      residentSize : 2288,
      virtualSize : 55861248 }
 

<a name="1JSModuleInternalRead"></a>


  internal.read(  filename  )  

Reads in a file and returns the content as string. 

<a name="1JSModuleInternalSPrintF"></a>


  internal.sprintf(  format  ,  argument1  , ...)  

Formats the arguments according to the format string  format  . 

<a name="1JSModuleInternalTime"></a>


  internal.time()  

Returns the current time in seconds.



    arango> time();
    1320574890.733971
    
    arango> time();
    1320574901.318164
 


