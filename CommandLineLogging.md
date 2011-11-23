# Command-Line Options for Logging

There are two different kinds of logs. Human-readable logs and
machine-readable logs. The human-readable logs are used to provide an
administration with information about the server. The machine-readable
logs are used to provide statistics about executed requests and timings
about computation steps.

<b>--log.file <em>filename</em></b>

This option allows the user to specify the name of a file to which
information is logged. By default, if no log file is specified, the
standard output is used. Note that, if the file named by
<em>filename</em> does not exist, it will be created. However, if the
file already exists, output is appended to the file. Use `+` to log to
standard error. Use `-` to log to standard output. Use `""` to disable
logging to file.

<b>--log.severity <em>severity</em></b>

This parameter provides a set of standard log severities which can be
used. The current arguments accepted are:

-   exception
-   technical
-   functional
-   development
-   human
-   all (human and non-human)
-   non-human (exception, technical, functional, and development)

The default is all.

<b>--log.syslog <em>arg</em></b>

If this option is set, then in addition to output being directed to the
standard output (or to a specified file, in the case that the command
line log.file option was set), log output is also sent to the system
logging facility. The <em>arg</em> is the system log facility to use.
See syslog for further details.

## Human Readable Logging

<b>--log.level <em>level</em></b>

Allows the user to choose the level of information which is logged by
the server. The argument <em>level</em> is specified as a string and can
be one of the values listed below. Note that, fatal errors, that is,
errors which cause the server to terminate, are always logged
irrespective of the log level assigned by the user.

-   fatal: Logs errors which cause the server to terminate.

Fatal errors generally indicate some inconsistency with the manner in
which the server has been coded. Fatal errors may also indicate a
problem with the platform on which the server is running. Fatal errors
always cause the server to terminate. For example,

`2010-09-20T07:32:12Z [4742] FATAL a http server has already been created`

-   error: Logs errors which the server has encountered.

These errors may not necessarily result in the termination of the
server. For example,

`2010-09-17T13:10:22Z [13967] ERROR strange log level 'errors', going to 'warning'`

-   warning: Provides information on errors encountered by the server,
    which are not necessarily detrimental to it's continued operation.

For example,

`2010-09-20T08:15:26Z [5533] WARNING got corrupted HTTP request 'POS?'`

Note that, setting the log level to warning will also result in all
errors to be logged as well.

-   info: Logs information about the status of the server.

For example,

`2010-09-20T07:40:38Z [4998] INFO SimpleVOC ready for business`

Note that, setting the log level to info will also result in all errors
and warnings to be logged as well.

-   debug: Logs all errors, all warnings and debug information.

Debug log information is generally useful to find out the state of the
server in the case of an error. For example,

`2010-09-17T13:02:53Z [13783] DEBUG ([ApplicationServer/ApplicationServerImpl.cpp](ApplicationServerImpl_8cpp):1200) opened port 7000 for any`

Note that, setting the log level to debug will also result in all
errors, warnings and server status information to be logged as well.

-   trace: As the name suggests, logs information which may be useful to
    trace problems encountered with using the server.

For example,

`2010-09-20T08:23:12Z [5687] TRACE ([ApplicationServer/ApplicationServerImpl.cpp](ApplicationServerImpl_8cpp):1088) trying to open port 8000 for http requests, token = '0'`

Note that, setting the log level to trace will also result in all
errors, warnings, status information, and debug information to be logged
as well.

<b>--log.line-number</b>

Normally, if an human readable fatal, error, warning or info message is
logged, no information about the file and line number is provided. The
file and line number is only logged for debug and trace message. This
option can be use to always log these pieces of information.

<b>--log.prefix <em>prefix</em></b>

This option is used specify an prefix to logged text.

<b>--log.thread</b>

Whenever log output is generated, the process ID is written as part of
the log information. Setting this option appends the thread id of the
calling thread to the process id. For example,

`2010-09-20T13:04:01Z [19355] INFO SimpleVOC ready for business`
`2010-09-20T13:04:01Z [19355] INFO VOC version 1.6.1 (6734:6766)`

when no thread is logged and

`2010-09-20T13:04:17Z [19371-18446744072487317056] INFO SimpleVOC ready for business`
`2010-09-20T13:04:17Z [19371-18446744072487317056] INFO VOC version 1.6.1 (6734:6766)`

when this command line option is set.

## Maschine Readable Logging

<b>--log.application <em>name</em></b>

Specifies the <em>name</em> of the application which should be logged if
this item of information is to be logged.

<b>--log.facility <em>name</em></b>

Specifies the name of the server instance which should be logged if this
item of information is to be logged.

<b>--log.format <em>format</em></b>

If the log output is machine (or machine readable), then this parameter
allows you to configure the format of the output. The following
placeholders are available:

-   `%A` the application name
-   `%C` the category which caused the output (e.g. FATAL, ERROR,
    WARNING etc.)
-   `%E` extras
-   `%F` facility
-   `%H` the host name to log
-   `%K` task
-   `%M` message identifier
-   `%P` peg
-   `%S` severity
-   `%T` date/time stamp
-   `%U` measure unit
-   `%V` measure value
-   `%Z` date/time stamp in GMT (zulu)
-   `%f` source code module
-   `%l` source code line
-   `%m` source code method
-   `%p` pid
-   `%s` pthread identifier
-   `%t` tid
-   `%u` user identifier
-   `%x` the actual text

The default format is

`%Z;1;%S;%C;%H;%p-%t;%F;%A;%f;%m;%K;%f:%l;%x;%P;%u;%V;%U;%E`

<b>--log.hostname <em>name</em></b>

Specifies the <em>name</em> of the operating environment (the
"hostname") which should be logged if this item of information is to be
logged. Note that there is no default hostname.
