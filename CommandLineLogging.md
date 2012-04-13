# Command-Line Options for Logging

There are two different kinds of logs. Human-readable logs and machine-readable logs. The human-readable logs are used to provide an administration with information about the server. The machine-readable logs are used to provide statistics about executed requests and timings about computation steps.

<hr>

 <ol><li><a href="CommandLineLogging#wiki-1CommandLineLoggingGeneral">General Logging Options</a> <ol><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFile">log.file</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogSeverity">log.severity</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogSyslog">log.syslog</a> </li></ol>
</li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingHuman">Human Readable Logging</a> <ol><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogLevel">log.level</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogLineNumber">log.line-number</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogPrefix">log.prefix</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogThread">log.thread</a> </li></ol>
</li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingMachine">Maschine Readable Logging</a> <ol><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogApplication">log.application</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFacility">log.facility</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFormat">log.format</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogHostName">log.hostname</a> </li></ol>
</li></ol>



 <hr>



<a name="1CommandLineLoggingGeneral"></a>

## General Logging Options

<a name="1CommandLineLoggingLogFile"></a>
<b>--log.file <em>filename</em></b>

This option allows the user to specify the name of a file to which information is logged. By default, if no log file is specified, the standard output is used. Note that, if the file named by <em>filename</em> does not exist, it will be created. However, if the file already exists, output is appended to the file. Use <tt>+</tt> to log to standard error. Use <tt>-</tt> to log to standard output. Use <tt>""</tt> to disable logging to file. 


 <hr>



<a name="1CommandLineLoggingLogSeverity"></a>
<b>--log.severity <em>severity</em></b>

This parameter provides a set of standard log severities which can be used. The currently accepted <em>severities</em> are:

<ul><li>exception</li><li>technical</li><li>functional</li><li>development</li><li>human</li><li>all (human and non-human)</li><li>non-human (exception, technical, functional, and development)</li></ul>


The default is all. 


 <hr>



<a name="1CommandLineLoggingLogSyslog"></a>
<b>--log.syslog <em>arg</em></b>

If this option is set, then in addition to output being directed to the standard output (or to a specified file, in the case that the command line log.file option was set), log output is also sent to the system logging facility. The <em>arg</em> is the system log facility to use. See syslog for further details.

The value of <em>arg</em> depends on your syslog configuration. In general it will be <tt>user</tt>. Fatal messages are mapped to <tt>crit</tt>, so if <em>arg</em> is <tt>user</tt>, these messages will be logged as <tt>user.crit</tt>. Error messages are mapped to <tt>err</tt>. Warnings are mapped to <tt>warn</tt>. Info messages are mapped to <tt>notice</tt>. Debug messages are mapped to <tt>info</tt>. Trace messages are mapped to <tt>debug</tt>. 




<a name="1CommandLineLoggingHuman"></a>

## Human Readable Logging

<a name="1CommandLineLoggingLogLevel"></a>
<b>--log.level <em>level</em></b>

<b>--log <em>level</em></b>

Allows the user to choose the level of information which is logged by the server. The argument <em>level</em> is specified as a string and can be one of the values listed below. Note that, fatal errors, that is, errors which cause the server to terminate, are always logged irrespective of the log level assigned by the user. The variant <tt>log.level</tt> can be used in configuration files, the variant <tt>log</tt> for command line options.

<ul><li>fatal: Logs errors which cause the server to terminate.</li></ul>


Fatal errors generally indicate some inconsistency with the manner in which the server has been coded. Fatal errors may also indicate a problem with the platform on which the server is running. Fatal errors always cause the server to terminate. For example,

<tt>2010-09-20T07:32:12Z [4742] FATAL a http server has already been created</tt>

<ul><li>error: Logs errors which the server has encountered.</li></ul>


These errors may not necessarily result in the termination of the server. For example,

<tt>2010-09-17T13:10:22Z [13967] ERROR strange log level 'errors', going to 'warning'</tt>

<ul><li>warning: Provides information on errors encountered by the server, which are not necessarily detrimental to it's continued operation.</li></ul>


For example,

<tt>2010-09-20T08:15:26Z [5533] WARNING got corrupted HTTP request 'POS?'</tt>

Note that, setting the log level to warning will also result in all errors to be logged as well.

<ul><li>info: Logs information about the status of the server.</li></ul>


For example,

<tt>2010-09-20T07:40:38Z [4998] INFO SimpleVOC ready for business</tt>

Note that, setting the log level to info will also result in all errors and warnings to be logged as well.

<ul><li>debug: Logs all errors, all warnings and debug information.</li></ul>


Debug log information is generally useful to find out the state of the server in the case of an error. For example,

<tt>2010-09-17T13:02:53Z [13783] DEBUG opened port 7000 for any</tt>

Note that, setting the log level to debug will also result in all errors, warnings and server status information to be logged as well.

<ul><li>trace: As the name suggests, logs information which may be useful to trace problems encountered with using the server.</li></ul>


For example,

<tt>2010-09-20T08:23:12Z [5687] TRACE trying to open port 8000</tt>

Note that, setting the log level to trace will also result in all errors, warnings, status information, and debug information to be logged as well. 


 <hr>



<a name="1CommandLineLoggingLogLineNumber"></a>
<b>--log.line-number</b>

Normally, if an human readable fatal, error, warning or info message is logged, no information about the file and line number is provided. The file and line number is only logged for debug and trace message. This option can be use to always log these pieces of information. 


 <hr>



<a name="1CommandLineLoggingLogPrefix"></a>
<b>--log.prefix <em>prefix</em></b>

This option is used specify an prefix to logged text. 


 <hr>



<a name="1CommandLineLoggingLogThread"></a>
<b>--log.thread</b>

Whenever log output is generated, the process ID is written as part of the log information. Setting this option appends the thread id of the calling thread to the process id. For example,

<tt>2010-09-20T13:04:01Z [19355] INFO ready for business</tt>

when no thread is logged and

<tt>2010-09-20T13:04:17Z [19371-18446744072487317056] ready for business</tt>

when this command line option is set. 


 <hr>



<a name="1CommandLineLoggingMachine"></a>

## Maschine Readable Logging

<a name="1CommandLineLoggingLogApplication"></a>
<b>--log.application <em>name</em></b>

Specifies the <em>name</em> of the application which should be logged if this item of information is to be logged. 


 <hr>



<a name="1CommandLineLoggingLogFacility"></a>
<b>--log.facility <em>name</em></b>

Specifies the name of the server instance which should be logged if this item of information is to be logged. 


 <hr>



<a name="1CommandLineLoggingLogFormat"></a>
<b>--log.format <em>format</em></b>

If the log output is machine (or machine readable), then this parameter allows you to configure the format of the output. The following placeholders are available:

<ul><li><tt>%A</tt> the application name</li><li><tt>%C</tt> the category which caused the output (e.g. FATAL, ERROR, WARNING etc.)</li><li><tt>%E</tt> extras</li><li><tt>%F</tt> facility</li><li><tt>%H</tt> the host name to log</li><li><tt>%K</tt> task</li><li><tt>%M</tt> message identifier</li><li><tt>%P</tt> peg</li><li><tt>%S</tt> severity</li><li><tt>%T</tt> date/time stamp</li><li><tt>%U</tt> measure unit</li><li><tt>%V</tt> measure value</li><li><tt>%Z</tt> date/time stamp in GMT (zulu)</li><li><tt>%f</tt> source code module</li><li><tt>%l</tt> source code line</li><li><tt>%m</tt> source code method</li><li><tt>%p</tt> pid</li><li><tt>%s</tt> pthread identifier</li><li><tt>%t</tt> tid</li><li><tt>%u</tt> user identifier</li><li><tt>%x</tt> the actual text</li></ul>


The default format is

<tt>%Z;1;%S;%C;%H;%p-%t;%F;%A;%f;%m;%K;%f:%l;%x;%P;%u;%V;%U;%E</tt> 


 


 <hr>



<a name="1CommandLineLoggingLogHostName"></a>
<b>--log.hostname <em>name</em></b>

Specifies the <em>name</em> of the operating environment (the "hostname") which should be logged if this item of information is to be logged. Note that there is no default hostname. 


 


