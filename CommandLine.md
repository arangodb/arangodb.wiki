# Command-Line Options

<hr>

 <ol><li><a href="CommandLine#wiki-1CommandLineHelp">help</a> </li><li><a href="CommandLine#wiki-1CommandLineVersion">version</a> </li><li><a href="CommandLine#wiki-1CommandLineConfiguration">configuration</a> </li><li><a href="CommandLine#wiki-1CommandLineDaemon">daemon</a> </li><li><a href="CommandLine#wiki-1CommandLineSupervisor">supervisor</a> </li><li><a href="CommandLine#wiki-1CommandLineUid">uid</a> </li><li><a href="CommandLine#wiki-1CommandLineGid">gid</a> </li><li><a href="CommandLine#wiki-1CommandLinePidFile">pid-file</a> </li><li><a href="CommandLine#wiki-1CommandLineShowIoBackends">show-io-backends</a> </li></ol>



 <hr>



<a name="1GeneralOptions"></a>

## General Options

<a name="1CommandLineHelp"></a>


<b>--help</b>

<b>-h</b>

Prints a list of the most common options available and then exits. In order to see all options use <tt>--help-all</tt>. 


 <hr>



<a name="1CommandLineVersion"></a>


<b>--version</b>

<b>-v</b>

Prints the version of the server and exits. 


 <hr>



<a name="1CommandLineConfiguration"></a>


<b>--configuration <em>filename</em></b>

<b>-c <em>filename</em></b>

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


 <hr>



<a name="1CommandLineDaemon"></a>


<b>--daemon</b>

Runs the server as a daemon (as a background process). This parameter can only be set if the pid (process id) file is specified. That is, unless a value to the parameter pid-file is given, then the server will report an error and exit.

<hr>



<a name="1CommandLineSupervisor"></a>


<b>--supervisor</b>

Executes the server in supervisor mode. In the event that the server unexpectedly terminates due to an internal error, the supervisor will automatically restart the server. Setting this flag automatically implies that the server will run as a daemon. Note that, as with the daemon flag, this flag requires that the pid-file parameter will set.

<hr>



<a name="1CommandLineUid"></a>


<b>--uid <em>uid</em></b>

The name (identity) of the user the server will run as. If this parameter is not specified, the server will not attempt to change its UID, so that the UID used by the server will be the same as the UID of the user who started the server. If this parameter is specified, then the server will change its UID after opening ports and reading configuration files, but before accepting connections or opening other files (such as recovery files). This is useful when the server must be started with raised privileges (in certain environments) but security considerations require that these privileges be dropped once the server has started work.

Observe that this parameter cannot be used to bypass operating system security. In general, this parameter (and its corresponding relative gid) can lower privileges but not raise them. 


 <hr>



<a name="1CommandLineGid"></a>


<b>--gid <em>gid</em></b>

The name (identity) of the group the server will run as. If this parameter is not specified, then the server will not attempt to change its GID, so that the GID the server runs as will be the primary group of the user who started the server. If this parameter is specified, then the server will change its GID after opening ports and reading configuration files, but before accepting connections or opening other files (such as recovery files).

This parameter is related to the parameter uid. 


 <hr>



<a name="1CommandLinePidFile"></a>


<b>--pid-file <em>filename</em></b>

The name of the process ID file to use when running the server as a daemon. This parameter must be specified if either the flag <tt>daemon</tt> or <tt>supervisor</tt> is set. 


 <hr>



<a name="1CommandLineShowIoBackends"></a>


<b>--show-io-backends</b>

If this option is specified, then the server will list available backends and exit. This option is useful only when used in conjunction with the option scheduler.backend. An integer is returned (which is platform dependent) which indicates available backends on your platform. See libev for further details and for the meaning of the integer returned. This describes the allowed integers for <tt>scheduler.backend</tt>, see <a href="CommandLineScheduler">here</a> for details.

<hr>



Next steps:

<ol><li><a href="CommandLineAvocado">Command-Line Options for the AvocadoDB</a> </li><li><a href="CommandLineScheduler">Command-Line Options for Communication</a> </li><li><a href="CommandLineLogging">Command-Line Options for Logging</a> </li><li><a href="CommandLineRandom">Command-Line Options for Random Numbers</a> </li></ol>



 


