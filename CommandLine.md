# Command-Line Options

<hr>

<ul><li><a href="CommandLine">Command-Line Options</a> <ul><li><a href="CommandLine#wiki-1CommandLineGeneralOptions">General Options</a> <ul><li><a href="CommandLine#wiki-1CommandLineHelp">help</a> </li><li><a href="CommandLine#wiki-1CommandLineVersion">version</a> </li><li><a href="CommandLine#wiki-1CommandLineConfiguration">configuration</a> </li><li><a href="CommandLine#wiki-1CommandLineDaemon">daemon</a> </li><li><a href="CommandLine#wiki-1CommandLineSupervisor">supervisor</a> </li><li><a href="CommandLine#wiki-1CommandLineUid">uid</a> </li><li><a href="CommandLine#wiki-1CommandLineGid">gid</a> </li><li><a href="CommandLine#wiki-1CommandLinePidFile">pid-file</a> </li></ul>
</li><li><a href="CommandLine#wiki-1CommandLineArango">Command-Line Options for the ArangoDB</a> <ul><li><a href="CommandLine#wiki-1CommandLineArangoHttpPort">server.http-port</a> </li><li><a href="CommandLine#wiki-1CommandLineArangoAdminPort">server.admin-port</a> </li><li><a href="CommandLine#wiki-1CommandLineArangoDirectory">database.directory</a> </li><li><a href="CommandLine#wiki-1CommandLineArangoMaximalJournalSize">database.maximal-journal-size</a> </li><li><a href="CommandLine#wiki-1CommandLineArangoRemoveOnDrop">database.remove-on-drop</a> </li></ul>
</li><li><a href="CommandLine#wiki-1CommandLineLoggingInc">Command-Line Options for Logging</a> <ul><li><a href="CommandLineLogging#wiki-1CommandLineLoggingGeneral">General Logging Options</a> <ul><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFile">log.file</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogSeverity">log.severity</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogSyslog">log.syslog</a> </li></ul>
</li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingHuman">Human Readable Logging</a> <ul><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogLevel">log.level</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogLineNumber">log.line-number</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogPrefix">log.prefix</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogThread">log.thread</a> </li></ul>
</li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingMachine">Maschine Readable Logging</a> <ul><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogApplication">log.application</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFacility">log.facility</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogFormat">log.format</a> </li><li><a href="CommandLineLogging#wiki-1CommandLineLoggingLogHostName">log.hostname</a> </li></ul>
</li></ul>



  </li><li><a href="CommandLine#wiki-1CommandLineSchedulerInc">Command-Line Options for Communication</a> <ul><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerThreads">scheduler.threads</a> </li><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerBackend">scheduler.backend</a> </li><li><a href="CommandLineScheduler#wiki-1CommandLineSchedulerShowIoBackends">show-io-backends</a> </li></ul>



  </li><li><a href="CommandLine#wiki-1CommandLineRandomInc">Command-Line Options for Random Numbers</a> <ul><li><a href="CommandLineRandom#wiki-1CommandLineRandomGenerator">random.generator</a> </li><li><a href="CommandLineRandom#wiki-1CommandLineRandomGenerator">random.no-seed</a> </li></ul>



  </li></ul>
</li></ul>



<hr>

 

<a name="1CommandLineGeneralOptions"></a>

## General Options

<a name="1CommandLineHelp"></a>
 <hr>

<tt><b>--help</b></tt><hr>

 <hr>

<tt><b>-h</b></tt><hr>

 Prints a list of the most common options available and then exits. In order to see all options use <tt>--help-all</tt>. 




<a name="1CommandLineVersion"></a>
 <hr>

<tt><b>--version</b></tt><hr>

 <hr>

<tt><b>-v</b></tt><hr>

 Prints the version of the server and exits. 




<a name="1CommandLineConfiguration"></a>
 <hr>

<tt><b>--configuration <em>filename</em></b></tt><hr>

 <hr>

<tt><b>-c <em>filename</em></b></tt><hr>

 Specifies the name of the configuration file to use.

If this command is not passed to the server, then by default, the server will attempt to first locate a file named <tt>~/SERVER/SERVER.conf</tt> in the user's home directory, where <em>SERVER</em> is the name of the corresponding server.

If no such file is found, the server will proceed to look for a file <tt>/etc/SERVER.conf</tt> in the system configuration directory. The default installation specifies the system configuration directory as /etc. Therefore, in case that no configuration file is found in the user's home directory, the server will proceed to look for a file named <tt>/etc/SERVER.conf</tt>.

Only command line options with a value should be set within the configuration file. Command line options which act as flags should be entered on the command line when starting the server.

White space is ignored. Each option is specified on a separate line in the form

    key = value 


Alternatively, a header section can be specified and options pertaining to that section can be specified in a shorter form

    [log] 
    level = trace


rather than specifying

    log.level = trace 


Comments can be placed in the configuration file, only if the line begins with one or more hash symbols (#).

There may be occasions where a configuration file exists and the user wishes to override configuration settings stored in a configuration file. Any settings specified on the command line will overwrite the same setting when it appears in a configuration file. If the user wishes to completely ignore configuration files without necessarily deleting the file (or files), then add the command line option

    -c none 


or

    --configuration none 


when starting up the server. Note that, the word <tt>none</tt> is case-insensitive. 




<a name="1CommandLineDaemon"></a>
 <hr>

<tt><b>--daemon</b></tt><hr>

 Runs the server as a daemon (as a background process). This parameter can only be set if the pid (process id) file is specified. That is, unless a value to the parameter pid-file is given, then the server will report an error and exit.

<a name="1CommandLineSupervisor"></a>
 <hr>

<tt><b>--supervisor</b></tt><hr>

 Executes the server in supervisor mode. In the event that the server unexpectedly terminates due to an internal error, the supervisor will automatically restart the server. Setting this flag automatically implies that the server will run as a daemon. Note that, as with the daemon flag, this flag requires that the pid-file parameter will set.

<a name="1CommandLineUid"></a>
 <hr>

<tt><b>--uid <em>uid</em></b></tt><hr>

 The name (identity) of the user the server will run as. If this parameter is not specified, the server will not attempt to change its UID, so that the UID used by the server will be the same as the UID of the user who started the server. If this parameter is specified, then the server will change its UID after opening ports and reading configuration files, but before accepting connections or opening other files (such as recovery files). This is useful when the server must be started with raised privileges (in certain environments) but security considerations require that these privileges be dropped once the server has started work.

Observe that this parameter cannot be used to bypass operating system security. In general, this parameter (and its corresponding relative gid) can lower privileges but not raise them. 




<a name="1CommandLineGid"></a>
 <hr>

<tt><b>--gid <em>gid</em></b></tt><hr>

 The name (identity) of the group the server will run as. If this parameter is not specified, then the server will not attempt to change its GID, so that the GID the server runs as will be the primary group of the user who started the server. If this parameter is specified, then the server will change its GID after opening ports and reading configuration files, but before accepting connections or opening other files (such as recovery files).

This parameter is related to the parameter uid. 




<a name="1CommandLinePidFile"></a>
 <hr>

<tt><b>--pid-file <em>filename</em></b></tt><hr>

 The name of the process ID file to use when running the server as a daemon. This parameter must be specified if either the flag <tt>daemon</tt> or <tt>supervisor</tt> is set. 




<a name="1CommandLineArango"></a>

## Command-Line Options for the ArangoDB

<a name="1CommandLineArangoHttpPort"></a>
 <hr>

<tt><b>--server.http-port <em>port</em></b></tt><hr>

 Specifies the <em>port</em> for HTTP requests by clients. This will bind to any address available. If you do not specify an admin port, then the http port will serve both client and administration request. If you have higher security requirements, you can use a special administration port.

<hr>

<tt><b>--server.http-port <em>address</em>:<em>port</em></b></tt><hr>

 Specifies the <em>address</em> and <em>port</em> for HTTP requests by clients. This will bind to the given <em>address</em>, which can be a numeric value like <tt>192.168.1.1</tt> or a name.

<hr>

<tt><b>--port <em>port</em></b></tt><hr>

 This variant can be used as command line option. 




<a name="1CommandLineArangoAdminPort"></a>
 <hr>

<tt><b>--server.admin-port <em>port</em></b></tt><hr>

 Specifies the <em>port</em> for HTTP requests by the administrator. This will bind to any address available.

<hr>

<tt><b>--server.admin-port <em>address</em>:<em>port</em></b></tt><hr>

 Specifies the <em>port</em> for HTTP requests by the administrator. This will bind to the given <em>address</em>, which can be a numeric value like 192.168.1.1 or a name. 




<a name="1CommandLineArangoDirectory"></a>
 <hr>

<tt><b>--ruby.startup-directory <em>directory</em></b></tt><hr>

 Specifies the <em>directory</em> path to alternate startup MRuby files. Normally, the server will start using built-in MRuby core functionality. To override the core functionality with a different implementation, this option can be used. semicolon separated list of module directories

<hr>

<tt><b>--javascript.modules-path <em>directory</em></b></tt><hr>

 Specifies the <em>directory</em> path with user defined JavaScript modules. Multiple paths can be specified separated with commas. path to the system action directory

<hr>

<tt><b>--ruby.action-directory <em>directory</em></b></tt><hr>

 Specifies the <em>directory</em> containg the system defined MRuby files that can be invoked as actions. number of action threads for MRuby

<hr>

<tt><b>--ruby.action-threads <em>number</em></b></tt><hr>

 Specifies the <em>number</em> of threads that are spawned to handle MRuby action requests using MRuby. path to the database

<hr>

<tt><b>--database.directory <em>directory</em></b></tt><hr>

 The directory containing the collections and data-files. Defaults to <tt>/var/lib/arango</tt>.

<hr>

<tt><b><em>directory</em></b></tt><hr>

 When using the command line version, you can simply supply the database directory as argument.

<b>Examples</b>



    > ./arangod /tmp/vocbase
    2012-05-13T12:37:08Z [8145] INFO no user init file '/home/fceller/.arango/arango.conf' found
    2012-05-13T12:37:08Z [8145] INFO using built-in JavaScript startup files
    2012-05-13T12:37:08Z [8145] INFO ArangoDB (version 0.5.0) is ready for business
    2012-05-13T12:37:08Z [8145] INFO HTTP client/admin port: 127.0.0.1:8529
    2012-05-13T12:37:08Z [8145] INFO Have Fun!
 




<a name="1CommandLineArangoMaximalJournalSize"></a>
 <hr>

<tt><b>--database.maximal-journal-size <em>size</em></b></tt><hr>

 Maximal size of journal in bytes. Can be overwritten when creating a new collection. Note that this also limits the maximal size of a single document.

The default is <tt>32MB</tt>. 




<a name="1CommandLineArangoRemoveOnDrop"></a>
 <hr>

<tt><b>--database.remove-on-drop <em>flag</em></b></tt><hr>

 If <tt>true</tt> and you drop a collection, then they directory and all associated datafiles will be removed from disk. If <tt>false</tt>, then they collection directory will be renamed to <tt>deleted-...</tt>, but remains on hard disk. To restore such a dropped collection, you can rename the directory back to <tt>collection-...</tt>, but you must also edit the file <tt>parameter.json</tt> inside the directory.

The default is <tt>true</tt>. 




<a name="1CommandLineSchedulerInc"></a>

## Command-Line Options for Communication

<a name="1CommandLineSchedulerThreads"></a>
 <hr>

<tt><b>--scheduler.threads <em>arg</em></b></tt><hr>

 An integer argument which sets the number of threads to use in the IO scheduler. The default is 1. 




<a name="1CommandLineSchedulerBackend"></a>
 <hr>

<tt><b>--scheduler.backend <em>arg</em></b></tt><hr>

 The I/O method used by the event handler. The default (if this option is not specified) is to try all recommended backends. This is platform specific. See libev for further details and the meaning of select, poll and epoll. 




<a name="1CommandLineSchedulerShowIoBackends"></a>
 <hr>

<tt><b>--show-io-backends</b></tt><hr>

 If this option is specified, then the server will list available backends and exit. This option is useful only when used in conjunction with the option scheduler.backend. An integer is returned (which is platform dependent) which indicates available backends on your platform. See libev for further details and for the meaning of the integer returned. This describes the allowed integers for <tt>scheduler.backend</tt>, see <a href="CommandLineScheduler">here</a> for details. 




<a name="1CommandLineLoggingInc"></a>

## Command-Line Options for Logging

There are two different kinds of logs. Human-readable logs and machine-readable logs. The human-readable logs are used to provide an administration with information about the server. The machine-readable logs are used to provide statistics about executed requests and timings about computation steps.




<a name="1CommandLineRandomInc"></a>

## Command-Line Options for Random Numbers

<a name="1CommandLineRandomGenerator"></a>
 <hr>

<tt><b>--random.generator <em>arg</em></b></tt><hr>

 The argument is an integer (1,2,3 or 4) which sets the manner in which random numbers are generated. The default method (3) is to use the a non-blocking random (or pseudorandom) number generator supplied by the operating system. Specifying an argument of 2, uses a blocking random (or pseudorandom) number generator. Specifying an argument 1 sets a pseudorandom number generator using an implication of the Mersenne Twister MT19937 algorithm. Algorithm 4 is a combination of the blocking random number generator and the Mersenne Twister.

<hr>

<tt><b>--random.no-seed</b></tt><hr>

 By default, the random generator is seeded. Setting this option causes the random number generator not to be seeded. (Seeding the random number generator only occurs if the generator is set to Mersenne, refer to random.generator for details.) 


 


 


