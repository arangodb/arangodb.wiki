# Starting and stopping

The AvocadoDB has two mode of operations: as server, where it will
answer to HTTP request, see <a href="HttpInterface">Lightweight HTTP
Interface</a>, and a debug shell, where you can access the database
directly. Using the debug shell always you to issue all command normally
available in actions and transactions, see
<a href="AvocadoScript">Avocado Script</a>.

The following main command-line options are available.

<tt><b>--database.directory <em>directory</em></b></tt>

The directory containing the collections and data-files. Defaults to
<tt>/var/lib/avocado</tt>.

<tt><b>--shell</b></tt>

Opens a debug shell instead of starting the HTTP server.

<tt><b>--log.level <em>level</em></b></tt>

Allows the user to choose the level of information which is logged by
the server. The arg is specified as a string and can be one of the
following values: fatal, error, warning, info, debug, trace. For more
information see <a href="CommandLineLogging">here</a>.
