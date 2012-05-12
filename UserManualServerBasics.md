# Basics

The AvocadoDB groups documents into collections. Each collection can be accessed using queries. For simple queries involving just one collection, you can use a simple interface from within JavaScript code, see AvocadoDB shell user manual. This interface allows you to select documents from one collection based on simple search criteria. For more complex queries, you can use the Avocado Query Language, which is an evolution of SQL resp. UNQL.

<hr>

<ul><li><a href="UserManualServerBasics">Basics</a> <ul><li><a href="UserManualServerBasics#wiki-1UserManualServerStartStop">Starting the AvocadoDB</a> <ul><li><a href="UserManualServerBasics#wiki-1UserManualServerStartStopHttp">Starting the HTTP Server</a> </li><li><a href="UserManualServerBasics#wiki-1UserManualServerStartStopDebug">Starting the Emergency Console</a> </li><li><a href="UserManualServerBasics#wiki-1UserManualServerStartStopOptions">Frequently Used Options</a> </li></ul>
</li></ul>
</li></ul>



<hr>

 

<a name="1UserManualServerStartStop"></a>

## Starting the AvocadoDB

The AvocadoDB has two modes of operation: as server, where it will answer to client requests and an emergency console, where you can access the database directly. The latter should - as the name suggests - only be used in case of an emergency, for example, a corrupted collection. Using the emergency console allows you to issue all commands normally available in actions and transactions.

You should never start more than one server for the same database, independent from the mode of operation.

<a name="1UserManualServerStartStopHttp"></a>

### Starting the HTTP Server

The following command starts the AvocadoDB in server mode. You will be able to access the server using HTTP request on port 8529. See below for a list of frequently used options, see <a href="CommandLine">here</a> for a complete list.

    > ./avocado --port 8529 /tmp/vocbase
    2011-12-05T09:58:31Z  [2690] INFO AvocadoDB (version 1 (9711)) is ready for business
    2011-12-05T09:58:31Z  [2690] INFO HTTP client port: 8529
    2011-12-05T09:58:31Z  [2690] INFO HTTP admin port: localhost:8530
    2011-12-05T09:58:31Z  [2690] INFO Have Fun!


<a name="1UserManualServerStartStopDebug"></a>

### Starting the Emergency Console

The following command starts a emergency console. See below for a list of frequently used options, see <a href="CommandLine">here</a> for a complete list.

    > ./avocado --shell --log error /tmp/vocbase
    AvocadoDB shell [V8 version 3.6.5.1, DB version 1 (9650)]
    
    avocado> 1 + 2;
    3
    
    avocado> db.geo.count();
    703


<a name="1UserManualServerStartStopOptions"></a>

### Frequently Used Options

The following command-line options are frequently used. For a full list of options see <a href="CommandLine">here</a>.

<b><em>database-directory</em></b>

Uses the <em>database-directory</em> as base directory. There is an alternative version available for use in configuration files, see <a href="CommandLineAvocado">here</a>.

<b>--help</b>

<b>-h</b>

Prints a list of the most common options available and then exits. In order to see all options use <tt>--help-all</tt>. 




<b>--log <em>level</em></b>

Allows the user to choose the level of information which is logged by the server. The <em>level</em> is specified as a string and can be one of the following values: fatal, error, warning, info, debug, trace. For more information see <a href="CommandLineLogging">here</a>.

<b>--server.http-port <em>port</em></b>

Specifies the <em>port</em> for HTTP requests by clients. This will bind to any address available. If you do not specify an admin port, then the http port will serve both client and administration request. If you have higher security requirements, you can use a special administration port.

<b>--server.http-port <em>address</em>:<em>port</em></b>

Specifies the <em>port</em> for HTTP requests by clients. This will bind to the given <em>address</em>, which can be a numeric value like <tt>192.168.1.1</tt> or a name.

<b>--port <em>port</em></b>

This variant can be used as command line option. 




<b>--shell</b>

Opens a debug shell instead of starting the HTTP server. 


