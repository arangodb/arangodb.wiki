# Module "internal"

The following functions are used internally.

<hr>

 <ol><li><a href="JSModuleInternal#wiki-1JSModuleInternalExecute">internal.execute</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalLoad">internal.load</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalLog">internal.log</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalLogLevel">internal.logLevel</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalOutput">internal.output</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalProcessStat">internal.processStat</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalRead">internal.read</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalSPrintF">internal.sprintf</a> </li><li><a href="JSModuleInternal#wiki-1JSModuleInternalTime">internal.time</a> </li></ol>


 <hr>



<a name="1JSModuleInternalExecute"></a>
 XMLMISSING internal.execute( XMLMISSING script XMLMISSING ,  XMLMISSING sandbox XMLMISSING ,  XMLMISSING filename XMLMISSING ) XMLMISSING 

Executes the  XMLMISSING script XMLMISSING  with the  XMLMISSING sandbox XMLMISSING  as context. Global variables assigned inside the  XMLMISSING script XMLMISSING , will be visible in the  XMLMISSING sandbox XMLMISSING  object after execution. The  XMLMISSING filename XMLMISSING  is used for displaying error messages.

If  XMLMISSING sandbox XMLMISSING  is undefined, then  XMLMISSING execute XMLMISSING  uses the current context. 

 <hr>



<a name="1JSModuleInternalLoad"></a>
 XMLMISSING internal.load( XMLMISSING filename XMLMISSING ) XMLMISSING 

Reads in a files and executes the contents in the current context. 

 <hr>



<a name="1JSModuleInternalLog"></a>
 XMLMISSING internal.log( XMLMISSING level XMLMISSING ,  XMLMISSING message XMLMISSING ) XMLMISSING 

Logs the  XMLMISSING message XMLMISSING  at the given log  XMLMISSING level XMLMISSING .

Valid log-level are:

<ul><li>fatal</li><li>error</li><li>warning</li><li>info</li><li>debug</li><li>trace </li></ul>


 <hr>



<a name="1JSModuleInternalLogLevel"></a>
 XMLMISSING internal.logLevel() XMLMISSING 

Returns the current log-level as string.

    arango> logLevel();
    "info"


 XMLMISSING internal.logLevel( XMLMISSING level XMLMISSING ) XMLMISSING 

Changes the current log-level. Valid log-level are:

<ul><li>fatal</li><li>error</li><li>warning</li><li>info</li><li>debug</li><li>trace</li></ul>


    arango> logLevel("debug");
    "debug"
 

 <hr>



<a name="1JSModuleInternalOutput"></a>
 XMLMISSING internal.output( XMLMISSING string1 XMLMISSING ,  XMLMISSING string2 XMLMISSING ,  XMLMISSING string3 XMLMISSING , ...) XMLMISSING 

Outputs the arguments to standard output.

    arango> output("Hallo", " ", "World", "\\n");
    Hallo World
 

 <hr>



<a name="1JSModuleInternalProcessStat"></a>
 XMLMISSING internal.processStat() XMLMISSING 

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
 XMLMISSING internal.read( XMLMISSING filename XMLMISSING ) XMLMISSING 

Reads in a file and returns the content as string. 

 <hr>



<a name="1JSModuleInternalSPrintF"></a>
 XMLMISSING internal.sprintf( XMLMISSING format XMLMISSING ,  XMLMISSING argument1 XMLMISSING , ...) XMLMISSING 

Formats the arguments according to the format string  XMLMISSING format XMLMISSING . 

 <hr>



<a name="1JSModuleInternalTime"></a>
 XMLMISSING internal.time() XMLMISSING 

Returns the current time in seconds.

    arango> time();
    1320574890.733971
    
    arango> time();
    1320574901.318164
 

 


