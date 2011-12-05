# Command-Line Options

<ol><li>
configuration
</li></ol>





## General Options

<b>--configuration <em>filename</em></b>

<b>-c <em>filename</em></b>

Specifies the name of the configuration file to use.

If this command is not passed to the server, then by default, the server
will attempt to first locate a file named <tt>\~/SERVER/SERVER.conf</tt>
in the user's home directory, where <em>SERVER</em> is the name of the
corresponding server.

If no such file is found, the server will proceed to look for a file
<tt>/etc/SERVER.conf</tt> in the system configuration directory. The
default installation specifies the system configuration directory as
/etc. Therefore, in case that no configuration file is found in the
user's home directory, the server will proceed to look for a file named
<tt>/etc/SERVER.conf</tt>.

Only command line options with a value should be set within the
configuration file. Command line options which act as flags should be
entered on the command line when starting the server.

White space is ignored. Each option is specified on a separate line in
the form

    key = value 

Alternatively, a header section can be specified and options pertaining
to that section can be specified in a shorter form

    [log] 
    level = trace

rather than specifying

    log.level = trace 

Comments can be placed in the configuration file, only if the line
begins with one or more hash symbols (\#).

There may be occasions where a configuration file exists and the user
wishes to override configuration settings stored in a configuration
file. Any settings specified on the command line will overwrite the same
setting when it appears in a configuration file. If the user wishes to
completely ignore configuration files without necessarily deleting the
file (or files), then add the command line option

    -c none 

or

    --configuration none 

when starting up the server. Note that, the word <tt>none</tt> is
case-insensitive.

<b>--daemon</b>

Runs the server as a daemon (as a background process). This parameter
can only be set if the pid (process id) file is specified. That is,
unless a value to the parameter pid-file is given, then the server will
report an error and exit.

<b>--gid <em>gid</em></b>

The name (identity) of the group the server will run as. If this
parameter is not specified, then the server will not attempt to change
its GID, so that the GID the server runs as will be the primary group of
the user who started the server. If this parameter is specified, then
the server will change its GID after opening ports and reading
configuration files, but before accepting connections or opening other
files (such as recovery files).

This parameter is related to the parameter uid.

<b>--help</b>

<b>-h</b>

Prints a list of the most common options available and then exits. In
order to see all options use --help-all.

<b>--version</b>

<b>-v</b>

Prints the version of the server and exits.

Next steps:

<ul><li>
<a href="CommandLineAvocado">Command-Line Options for the AvocadoDB</a>
</li><li>
<a href="CommandLineLogging">Command-Line Options for Logging</a>
</li></ul>





