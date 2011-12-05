# Starting and Stopping the AvocadoDB

The AvocadoDB has two mode of operations: as server, where it will
answer to HTTP request, see <a href="HttpInterface">Lightweight HTTP
Interface</a>, and a debug shell, where you can access the database
directly. Using the debug shell always you to issue all command normally
available in actions and transactions, see
<a href="AvocadoScript">Avocado Script</a>.

You should never start more than one server for the same database,
independent from the mode of operation.

<hr>

<ol><li>
Frequently Used Options
</li><li>
Starting the Debug Shell
</li></ol>





## Frequently Used Options

The following main command-line options are available.

<b>--shell</b>

Opens a debug shell instead of starting the HTTP server.

<b>avocado <em>database-directory</em></b>

Uses the <em>database-directory</em> as base directory. There is an
alternative version available for use in configuration files, see
<a href="CommandLineAvocado">Command-Line Options for AvocadoDB</a>.

<b>--log <em>level</em></b>

Allows the user to choose the level of information which is logged by
the server. The arg is specified as a string and can be one of the
following values: fatal, error, warning, info, debug, trace. For more
information see <a href="CommandLineLogging">here</a>.

## Starting the Debug Shell

    > ./avocado --database.directory /tmp/vocbase --shell --log.level error
    AvocadoDB shell [V8 version 3.6.5.1, DB version 1 (9650)]

    avocado> 1 + 2;
    3

    avocado> db.geo.count();
    703
