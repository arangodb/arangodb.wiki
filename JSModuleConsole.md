# Module "console"




<ul><li><a href="JSModuleConsole#wiki-1JSModuleConsoleIntro">Console Module </a>
<ul><li><a href="JSModuleConsole#wiki-1JSModuleConsoleDebug">console.debug</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleError">console.error</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleInfo">console.info</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleLog">console.log</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleWarn">console.warn</a></li>
<li><a href="JSModuleConsole#wiki-1JSModuleConsoleGetline">console.getline</a> </li>
</ul>
</li>
</ul>


 

<a name="1JSModuleConsoleIntro"></a>

## Console Module 

The implementation follows the CommonJS specification <a href="http://wiki.commonjs.org/wiki/Console">Console</a>.

<a name="1JSModuleConsoleDebug"></a>


  console.debug(  format  ,  argument1  , ...)  

Formats the arguments according to  format   and logs the result as debug message.

String substitution patterns, which can be used in  format  .


<ul><li><tt>%s</tt> string</li>
<li><tt>%d</tt>, <tt>%i</tt> integer</li>
<li><tt>%f</tt> floating point number</li>
<li><tt>%o</tt> object hyperlink </li>
</ul>


<a name="1JSModuleConsoleError"></a>


  console.error(  format  ,  argument1  , ...)  

Formats the arguments according to  format   and logs the result as error message. 

<a name="1JSModuleConsoleInfo"></a>


  console.info(  format  ,  argument1  , ...)  

Formats the arguments according to  format   and logs the result as info message. 

<a name="1JSModuleConsoleLog"></a>


  console.log(  format  ,  argument1  , ...)  

Formats the arguments according to  format   and logs the result as log message. 

<a name="1JSModuleConsoleWarn"></a>


  console.warn(  format  ,  argument1  , ...)  

Formats the arguments according to  format   and logs the result as warn message. 

<a name="1JSModuleConsoleGetline"></a>


  console.getline()  

Reads in a line from the console. 


