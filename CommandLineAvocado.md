# Command-Line Options for the AvocadoDB

<ol><li>
database.directory
</li><li>
server.admin-port
</li><li>
server.http-port
</li></ol>



<hr>



## General Options

<b>--database.directory <em>directory</em></b>

The directory containing the collections and data-files. Defaults to
<tt>/var/lib/avocado</tt>.

<b><em>directory</em></b>

When using the command line version, you can simply supply the database
directory as argument.

    > ./avocado /tmp/vocbase --port 8528 /tmp/vocbase
    2011-12-05T09:58:31Z  [2690] INFO AvocadoDB (version 1 (9711)) is ready for business
    2011-12-05T09:58:31Z  [2690] INFO HTTP client port: 8529
    2011-12-05T09:58:31Z  [2690] INFO HTTP admin port: localhost:8530
    2011-12-05T09:58:31Z  [2690] INFO Have Fun!

<b>--server.admin-port <em>port</em></b>

Specifies the <em>port</em> for HTTP requests by the administrator. This
will bind to any address available.

<b>--server.admin-port <em>address</em>:<em>port</em></b>

Specifies the <em>port</em> for HTTP requests by the administrator. This
will bind to the given <em>address</em>, which can be a numeric value
like 192.168.1.1 or a name.

<b>--server.http-port <em>port</em></b>

Specifies the <em>port</em> for HTTP requests by clients. This will bind
to any address available.

<b>--server.http-port <em>address</em>:<em>port</em></b>

Specifies the <em>port</em> for HTTP requests by clients. This will bind
to the given <em>address</em>, which can be a numeric value like
192.168.1.1 or a name.

<b>--port <em>port</em></b>

This variant can be used as command line options.
