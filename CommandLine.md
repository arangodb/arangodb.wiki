# Command-Line Options

 <a href="Transactions">prev</a> | <a href="UserManual">home</a> | <a href="Glossary">next</a> 
<ul><li><a href="CommandLine">Command-Line Options</a>
<ul><li><a href="CommandLine#wiki-1CommandLineGeneralOptions">General Options </a>
<ul><li><a href="CommandLine#wiki-1CommandLineHelp">help</a></li>
<li><a href="CommandLine#wiki-1CommandLineVersion">version</a></li>
<li><a href="CommandLine#wiki-1CommandLineUpgrade">upgrade</a></li>
<li><a href="CommandLine#wiki-1CommandLineConfiguration">configuration</a></li>
<li><a href="CommandLine#wiki-1CommandLineDaemon">daemon</a></li>
<li><a href="CommandLine#wiki-1CommandLineDefaultLanguage">default-language</a></li>
<li><a href="CommandLine#wiki-1CommandLineSupervisor">supervisor</a></li>
<li><a href="CommandLine#wiki-1CommandLineUid">uid</a></li>
<li><a href="CommandLine#wiki-1CommandLineGid">gid</a></li>
<li><a href="CommandLine#wiki-1CommandLinePidFile">pid-file</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineArangod">Command-Line Options for arangod </a>
<ul><li><a href="CommandLine#wiki-1CommandLineArangoEndpoint">server.endpoint</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoDisableAuthentication">server.disable-authentication</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoKeepAliveTimeout">server.keep-alive-timeout</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoKeyFile">server.keyfile</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoCaFile">server.cafile</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoSslProtocol">server.ssl-protocol</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoSslCacheMode">server.ssl-cache</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoSslOptions">server.ssl-options</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoSslCipherList">server.ssl-cipher-list</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoDisableAdminInterface">server.disable-admin-interface</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoDisableStatistics">server.disable-statistics</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoDirectory">database.directory</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoMaximalJournalSize">database.maximal-journal-size</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoWaitForSync">database.wait-for-sync</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoForceSyncProperties">database.force-sync-properties</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoForceSyncShapes">database.force-sync-shapes</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoRemoveOnDrop">database.remove-on-compacted</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoJsGcFrequency">javascript.gc-frequency</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoJsGcInterval">javascript.gc-interval</a></li>
<li><a href="CommandLine#wiki-1CommandLineArangoJsV8Options">javascript.v8-options</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineLogging">Command-Line Options for Logging </a>
<ul><li><a href="CommandLine#wiki-1CommandLineLoggingGeneral">General Logging Options </a>
<ul><li><a href="CommandLine#wiki-1CommandLineLoggingLogFile">log.file</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogSeverity">log.severity</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogSyslog">log.syslog</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineLoggingHuman">Human Readable Logging </a>
<ul><li><a href="CommandLine#wiki-1CommandLineLoggingLogLevel">log.level</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogLineNumber">log.line-number</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogPrefix">log.prefix</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogThread">log.thread</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogFilter">log.filter</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineLoggingMachine">Machine Readable Logging </a>
<ul><li><a href="CommandLine#wiki-1CommandLineLoggingLogApplication">log.application</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogFacility">log.facility</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogFormat">log.format</a></li>
<li><a href="CommandLine#wiki-1CommandLineLoggingLogHostName">log.hostname</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineScheduler">Command-Line Options for Communication </a>
<ul><li><a href="CommandLine#wiki-1CommandLineSchedulerThreads">scheduler.threads</a></li>
<li><a href="CommandLine#wiki-1CommandLineSchedulerBackend">scheduler.backend</a></li>
<li><a href="CommandLine#wiki-1CommandLineSchedulerShowIoBackends">show-io-backends</a></li>
</ul>
</li>
<li><a href="CommandLine#wiki-1CommandLineRandom">Command-Line Options for Random Numbers </a>
<ul><li><a href="CommandLine#wiki-1CommandLineRandomGenerator">random.generator</a></li>
<li><a href="CommandLine#wiki-1CommandLineRandomGenerator">random.no-seed</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1CommandLineGeneralOptions"></a>

## General Options 

<a name="1CommandLineHelp"></a>
 <tt>--help </tt>

 <tt>-h </tt>

Prints a list of the most common options available and then exits. In order to see all options use <tt>--help-all</tt>. 



<a name="1CommandLineVersion"></a>
 <tt>--version </tt>

 <tt>-v </tt>

Prints the version of the server and exits. 



<a name="1CommandLineUpgrade"></a>
 <tt>--upgrade </tt>

Specifying this option will make the server perform a database upgrade at start. A database upgrade will first compare the version number stored in the file VERSION in the database directory with the current server version.

If the two version numbers match, the server will start normally.

If the version number found in the database directory is higher than the version number the server is running, the server expects this is an unintentional downgrade and will warn about this. It will however start normally. Using the server in these conditions is however not recommended nor supported.

If the version number found in the database directory is lower than the version number the server is running, the server will check whether there are any upgrade tasks to perform. It will then execute all required upgrade tasks and print their statuses. If one of the upgrade tasks fails, the server will exit and refuse to start. Re-starting the server with the upgrade option will then again trigger the upgrade check and execution until the problem is fixed. If all tasks are finished, the server will start normally.

Whether or not this option is specified, the server will always perform a version check on startup. Running the server with a non-matching version number in the VERSION file will make the server refuse to start. 



<a name="1CommandLineConfiguration"></a>
 <tt>--configuration  <tt>filename</tt> </tt>

 <tt>-c  <tt>filename</tt> </tt>

Specifies the name of the configuration file to use.

If this command is not passed to the server, then by default, the server will attempt to first locate a file named <tt>~/.arango/arangod.conf</tt> in the user's home directory.

If no such file is found, the server will proceed to look for a file <tt>arangod.conf</tt> in the system configuration directory. The system configuration directory is platform-specific, and may be changed when compiling ArangoDB yourself. It may default to <tt>/etc</tt> or <tt>/usr/local/etc</tt>.

Only command line options with a value should be set within the configuration file. Command line options which act as flags should be entered on the command line when starting the server.

Whitespace in the configuration file is ignored. Each option is specified on a separate line in the form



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
 <tt>--daemon </tt>

Runs the server as a daemon (as a background process). This parameter can only be set if the pid (process id) file is specified. That is, unless a value to the parameter pid-file is given, then the server will report an error and exit.

<a name="1CommandLineDefaultLanguage"></a>
 <tt>--default-language  <tt>default-language</tt> </tt>

The default language ist used for sorting and comparing strings. The language value is a two-letter language code (ISO-639) or it is composed by a two-letter language code with and a two letter country code (ISO-3166). Valid languages are "de", "en", "en_US" or "en_UK".

The default default-language is set to be the system locale on that platform. 



<a name="1CommandLineSupervisor"></a>
 <tt>--supervisor </tt>

Executes the server in supervisor mode. In the event that the server unexpectedly terminates due to an internal error, the supervisor will automatically restart the server. Setting this flag automatically implies that the server will run as a daemon. Note that, as with the daemon flag, this flag requires that the pid-file parameter will set. 

    unix> ./arangod --supervisor --pid-file /var/run/arangodb.pid /tmp/vocbase/
    2012-06-27T15:58:28Z [10133] INFO starting up in supervisor mode


As can be seen (e.g. by executing the ps command), this will start a supervisor process and the actual database process: 

    unix> ps fax | grep arangod
    10137 ?        Ssl    0:00 ./arangod --supervisor --pid-file /var/run/arangodb.pid /tmp/vocbase/
    10142 ?        Sl     0:00  \_ ./arangod --supervisor --pid-file /var/run/arangodb.pid /tmp/vocbase/


When the database process terminates unexpectedly, the supervisor process will start up a new database process: 

    > kill -SIGSEGV 10142
    
    > ps fax | grep arangod
    10137 ?        Ssl    0:00 ./arangod --supervisor --pid-file /var/run/arangodb.pid /tmp/vocbase/
    10168 ?        Sl     0:00  \_ ./arangod --supervisor --pid-file /var/run/arangodb.pid /tmp/vocbase/


<a name="1CommandLineUid"></a>
 <tt>--uid  <tt>uid</tt> </tt>

The name (identity) of the user the server will run as. If this parameter is not specified, the server will not attempt to change its UID, so that the UID used by the server will be the same as the UID of the user who started the server. If this parameter is specified, then the server will change its UID after opening ports and reading configuration files, but before accepting connections or opening other files (such as recovery files). This is useful when the server must be started with raised privileges (in certain environments) but security considerations require that these privileges be dropped once the server has started work.

Observe that this parameter cannot be used to bypass operating system security. In general, this parameter (and its corresponding relative gid) can lower privileges but not raise them. 



<a name="1CommandLineGid"></a>
 <tt>--gid  <tt>gid</tt> </tt>

The name (identity) of the group the server will run as. If this parameter is not specified, then the server will not attempt to change its GID, so that the GID the server runs as will be the primary group of the user who started the server. If this parameter is specified, then the server will change its GID after opening ports and reading configuration files, but before accepting connections or opening other files (such as recovery files).

This parameter is related to the parameter uid. 



<a name="1CommandLinePidFile"></a>
 <tt>--pid-file  <tt>filename</tt> </tt>

The name of the process ID file to use when running the server as a daemon. This parameter must be specified if either the flag <tt>daemon</tt> or <tt>supervisor</tt> is set. 



<a name="1CommandLineArangod"></a>

## Command-Line Options for arangod 

<a name="1CommandLineArangoEndpoint"></a>
 <tt>--server.endpoint  <tt>endpoint</tt> </tt>

Specifies an  <tt>endpoint</tt> for HTTP requests by clients. Endpoints have the following pattern:
<ul><li>tcp://ipv4-address:port - TCP/IP endpoint, using IPv4</li>
<li>tcp://[ipv6-address]:port - TCP/IP endpoint, using IPv6</li>
<li>ssl://ipv4-address:port - TCP/IP endpoint, using IPv4, SSL encryption</li>
<li>ssl://[ipv6-address]:port - TCP/IP endpoint, using IPv6, SSL encryption</li>
<li>unix:///path/to/socket - Unix domain socket endpoint</li>
</ul>


If a TCP/IP endpoint is specified without a port number, then the default port (8529) will be used. If multiple endpoints need to be used, the option can be repeated multiple times.





    > ./arangod --server.endpoint tcp://127.0.0.1:8529 --server.endpoint ssl://127.0.0.1:8530 -server.keyfile server.pem /tmp/vocbase
    2012-07-26T07:07:47Z [8161] INFO using SSL protocol version 'TLSv1'
    2012-07-26T07:07:48Z [8161] INFO using endpoint 'ssl://127.0.0.1:8530' for http ssl requests
    2012-07-26T07:07:48Z [8161] INFO using endpoint 'tcp://127.0.0.1:8529' for http tcp requests
    2012-07-26T07:07:49Z [8161] INFO ArangoDB (version 1.1.alpha) is ready for business
    2012-07-26T07:07:49Z [8161] INFO Have Fun!


Note that if you are using SSL-encrypted endpoints, you must also supply the path to a server certificate using the --server.keyfile option. 



<a name="1CommandLineArangoDisableAuthentication"></a>
 <tt>--server.disable-authentication  <tt>value</tt> </tt>

Setting  <tt>value</tt> to true will turn off authentication on the server side so all clients can execute any action without authorisation and privilege checks.

The default value is <tt>false</tt>. 



<a name="1CommandLineArangoKeepAliveTimeout"></a>
 <tt>--server.keep-alive-timeout </tt>

Allows to specify the timeout for HTTP keep-alive connections. The timeout value must be specified in seconds. Idle keep-alive connections will be closed by the server automatically when the timeout is reached. A keep-alive-timeout value 0 will disable the keep alive feature entirely. 



<a name="1CommandLineArangoKeyFile"></a>
 <tt>--server.keyfile  <tt>filename</tt> </tt>

If SSL encryption is used, this option must be used to specify the filename of the server private key. The file must be PEM formatted and contain both the certificate and the server's private key.

The file specified by  <tt>filename</tt> should have the following structure:



    -----BEGIN CERTIFICATE-----
    
    (base64 encoded certificate)
    
    -----END CERTIFICATE-----
    -----BEGIN RSA PRIVATE KEY-----
    
    (base64 encoded private key)
    
    -----END RSA PRIVATE KEY-----


You may use certificates issued by a Certificate Authority or self-signed certificates. Self-signed certificates can be created by a tool of your choice. When using OpenSSL for creating the self-signed certificate, the following commands should create a valid keyfile:



    # create private key in file "server.key"
    openssl genrsa -des3 -out server.key 1024
    
    # create certificate signing request (csr) in file "server.csr"
    openssl req -new -key server.key -out server.csr
    
    # copy away original private key to "server.key.org"
    cp server.key server.key.org
    
    # remove passphrase from the private key
    openssl rsa -in server.key.org -out server.key
    
    # sign the csr with the key, creates certificate PEM file "server.crt"
    openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
    
    # combine certificate and key into single PEM file "server.pem"
    cat server.crt server.key > server.pem


For further information please check the manuals of the tools you use to create the certificate.

Note: the --server.keyfile option must be set if the server is started with at least one SSL endpoint. 



<a name="1CommandLineArangoCaFile"></a>
 <tt>--server.cafile  <tt>filename</tt> </tt>

This option can be used to specify a file with CA certificates that are sent to the client whenever the server requests a client certificate. If the file is specified, The server will only accept client requests with certificates issued by these CAs. Do not specify this option if you want clients to be able to connect without specific certificates.

The certificates in  <tt>filename</tt> must be PEM formatted.

Note: this option is only relevant if at least one SSL endpoint is used. 



<a name="1CommandLineArangoSslProtocol"></a>
 <tt>--server.ssl-protocol  <tt>value</tt> </tt>

Use this option to specify the default encryption protocol to be used. The following variants are available:
<ul><li>1: SSLv2</li>
<li>2: SSLv23</li>
<li>3: SSLv3</li>
<li>4: TLSv1</li>
</ul>


The default  <tt>value</tt> is 4 (i.e. TLSv1).

Note: this option is only relevant if at least one SSL endpoint is used. 



<a name="1CommandLineArangoSslCacheMode"></a>
 <tt>--server.ssl-cache  <tt>value</tt> </tt>

Set to true if SSL session caching should be used.

 <tt>value</tt> has a default value of <tt>false</tt> (i.e. no caching).

Note: this option is only relevant if at least one SSL endpoint is used, and only if the client supports sending the session id. 



<a name="1CommandLineArangoSslOptions"></a>
 <tt>--server.ssl-options  <tt>value</tt> </tt>

This option can be used to set various SSL-related options. Individual option values must be combined using bitwise OR.

Which options are available on your platform is determined by the OpenSSL version you use. The list of options available on your platform might be retrieved by the following shell command:



    > grep "#define SSL_OP_.*" /usr/include/openssl/ssl.h
    
    #define SSL_OP_MICROSOFT_SESS_ID_BUG                    0x00000001L
    #define SSL_OP_NETSCAPE_CHALLENGE_BUG                   0x00000002L
    #define SSL_OP_LEGACY_SERVER_CONNECT                    0x00000004L
    #define SSL_OP_NETSCAPE_REUSE_CIPHER_CHANGE_BUG         0x00000008L
    #define SSL_OP_SSLREF2_REUSE_CERT_TYPE_BUG              0x00000010L
    #define SSL_OP_MICROSOFT_BIG_SSLV3_BUFFER               0x00000020L
    ...


A description of the options can be found online in the OpenSSL documentation at: <a href="http://www.openssl.org/docs/ssl/SSL_CTX_set_options.html">http://www.openssl.org/docs/ssl/SSL_CTX_set_options.html</a>

Note: this option is only relevant if at least one SSL endpoint is used. 



<a name="1CommandLineArangoSslCipherList"></a>
 <tt>--server.ssl-cipher-list  <tt>cipher-list</tt> </tt>

This option can be used to restrict the server to certain SSL ciphers only, and to define the relative usage preference of SSL ciphers.

The format of  <tt>cipher-list</tt> is documented in the OpenSSL documentation.

To check which ciphers are available on your platform, you may use the following shell command:



    > openssl ciphers -v
    
    ECDHE-RSA-AES256-SHA    SSLv3 Kx=ECDH     Au=RSA  Enc=AES(256)  Mac=SHA1
    ECDHE-ECDSA-AES256-SHA  SSLv3 Kx=ECDH     Au=ECDSA Enc=AES(256)  Mac=SHA1
    DHE-RSA-AES256-SHA      SSLv3 Kx=DH       Au=RSA  Enc=AES(256)  Mac=SHA1
    DHE-DSS-AES256-SHA      SSLv3 Kx=DH       Au=DSS  Enc=AES(256)  Mac=SHA1
    DHE-RSA-CAMELLIA256-SHA SSLv3 Kx=DH       Au=RSA  Enc=Camellia(256) Mac=SHA1
    ...


The default value for  <tt>cipher-list</tt> is "ALL".

Note: this option is only relevant if at least one SSL endpoint is used. 



<a name="1CommandLineArangoDisableAdminInterface"></a>
 <tt>--disable-admin-interface  <tt>value</tt> </tt>

If this option is specified and  <tt>value</tt> is <tt>true</tt>, then the HTML administration interface at URL <tt><a href="http://server:port/">http://server:port/</a></tt> will be disabled and cannot used by any user at all.

<a name="1CommandLineArangoDisableStatistics"></a>
 <tt>--disable-statistics  <tt>value</tt> </tt>

If this option is  <tt>value</tt> is <tt>true</tt>, then ArangoDB's statistics gathering is turned off. Statistics gathering causes constant CPU activity so using this option to turn it off might relieve heavy-loaded instances. Note: this option is only available when ArangoDB has not been compiled with the option <tt>--disable-figures</tt>.

<a name="1CommandLineArangoDirectory"></a>
 <tt>--database.directory  <tt>directory</tt> </tt>

The directory containing the collections and datafiles. Defaults to <tt>/var/lib/arango</tt>. When specifying the database directory, please make sure the directory is actually writable by the arangod process.

You should further not use a database directory which is provided by a network filesystem such as NFS. The reason is that networked filesystems might cause inconsistencies when there are multiple parallel readers or writers or they lack features required by arangod (e.g. flock()).

 <tt> <tt>directory</tt> </tt>

When using the command line version, you can simply supply the database directory as argument.





    > ./arangod --server.endpoint tcp://127.0.0.1:8529 --database.directory /tmp/vocbase
 



<a name="1CommandLineArangoMaximalJournalSize"></a>
 <tt>--database.maximal-journal-size  <tt>size</tt> </tt>

Maximal size of journal in bytes. Can be overwritten when creating a new collection. Note that this also limits the maximal size of a single document.

The default is <tt>32MB</tt>. 



<a name="1CommandLineArangoWaitForSync"></a>
 <tt>--database.wait-for-sync  <tt>boolean</tt> </tt>

Default wait-for-sync value. Can be overwritten when creating a new collection.

The default is <tt>false</tt>. 



<a name="1CommandLineArangoForceSyncProperties"></a>
 <tt>--database.force-sync-properties  <tt>boolean</tt> </tt>

Force syncing of collection properties to disk after creating a collection or updating its properties.

If turned off, syncing will still happen for collection that have a waitForSync value of <tt>true</tt>. If turned on, syncing of properties will always happen, regardless of the value of waitForSync.

The default is <tt>true</tt>. 



<a name="1CommandLineArangoForceSyncShapes"></a>
 <tt>--database.force-sync-shapes  <tt>boolean</tt> </tt>

Force syncing of shape data to disk when writing shape information. If turned off, syncing will still happen for shapes of collections that have a waitForSync value of <tt>true</tt>. If turned on, syncing of shape data will always happen, regardless of the value of waitForSync.

The default is <tt>true</tt>. 



<a name="1CommandLineArangoRemoveOnDrop"></a>
 <tt>--database.remove-on-drop  <tt>flag</tt> </tt>

If <tt>true</tt> and you drop a collection, then they directory and all associated datafiles will be removed from disk. If <tt>false</tt>, then they collection directory will be renamed to <tt>deleted-...</tt>, but remains on hard disk. To restore such a dropped collection, you can rename the directory back to <tt>collection-...</tt>, but you must also edit the file <tt>parameter.json</tt> inside the directory.

The default is <tt>true</tt>. 



<a name="1CommandLineArangoJsGcFrequency"></a>
 <tt>--javascript.gc-frequency  <tt>frequency</tt> </tt>

Specifies the frequency (in seconds) for the automatic garbage collection of JavaScript objects. This setting is useful to have the garbage collection still work in periods with no or little numbers of requests. 



<a name="1CommandLineArangoJsGcInterval"></a>
 <tt>--javascript.gc-interval  <tt>interval</tt> </tt>

Specifies the interval (approximately in number of requests) that the garbage collection for JavaScript objects will be run in each thread. 



<a name="1CommandLineArangoJsV8Options"></a>
 <tt>--javascript.v8-options  <tt>options</tt> </tt>

Optional arguments to pass to the V8 Javascript engine. The V8 engine will run with default settings unless explicit options are specified using this option. The options passed will be forwarded to the V8 engine which will parse them on its own. Passing invalid options may result in an error being printed on stderr and the option being ignored.

Options need to be passed in one string, with V8 option names being prefixed with double dashes. Multiple options need to be separated by whitespace. To get a list of all available V8 options, you can use the value <tt>"&ndash;help"</tt> as follows: <pre>--javascript.v8-options "--help"
</pre>

Another example of specific V8 options being set at startup: <pre>--javascript.v8-options "--harmony --log"
</pre>

Names and features or usable options depend on the version of V8 being used, and might change in the future if a different version of V8 is being used in ArangoDB. Not all options offered by V8 might be sensible to use in the context of ArangoDB. Use the specific options only if you are sure that they are not harmful for the regular database operation. 

;

<a name="1CommandLineScheduler"></a>

## Command-Line Options for Communication 

<a name="1CommandLineSchedulerThreads"></a>
 <tt>--scheduler.threads  <tt>arg</tt> </tt>

An integer argument which sets the number of threads to use in the IO scheduler. The default is 1. 



<a name="1CommandLineSchedulerBackend"></a>
 <tt>--scheduler.backend  <tt>arg</tt> </tt>

The I/O method used by the event handler. The default (if this option is not specified) is to try all recommended backends. This is platform specific. See libev for further details and the meaning of select, poll and epoll. 



<a name="1CommandLineSchedulerShowIoBackends"></a>
 <tt>--show-io-backends </tt>

If this option is specified, then the server will list available backends and exit. This option is useful only when used in conjunction with the option scheduler.backend. An integer is returned (which is platform dependent) which indicates available backends on your platform. See libev for further details and for the meaning of the integer returned. This describes the allowed integers for <tt>scheduler.backend</tt>, see <a href="CommandLine#wiki-1CommandLineScheduler">here</a> for details.

<a name="1CommandLineLogging"></a>

## Command-Line Options for Logging 

There are two different kinds of logs. Human-readable logs and machine-readable logs. The human-readable logs are used to provide an administration with information about the server. The machine-readable logs are used to provide statistics about executed requests and timings about computation steps.

<a name="1CommandLineLoggingGeneral"></a>

### General Logging Options 

<a name="1CommandLineLoggingLogFile"></a>
 <tt>--log.file  <tt>filename</tt> </tt>

This option allows the user to specify the name of a file to which information is logged. By default, if no log file is specified, the standard output is used. Note that if the file named by  <tt>filename</tt> does not exist, it will be created. If the file cannot be created (e.g. due to missing file privileges), the server will refuse to start. If the specified file already exists, output is appended to that file.

Use <tt>+</tt> to log to standard error. Use <tt>-</tt> to log to standard output. Use <tt>""</tt> to disable logging to file. 



<a name="1CommandLineLoggingLogSeverity"></a>
 <tt>--log.severity  <tt>severity</tt> </tt>

This parameter provides a set of standard log severities which can be used. The currently accepted  <tt>severities</tt> are:


<ul><li>exception</li>
<li>technical</li>
<li>functional</li>
<li>development</li>
<li>human</li>
<li>all (human and non-human)</li>
<li>non-human (exception, technical, functional, and development)</li>
</ul>


The default is all. 



<a name="1CommandLineLoggingLogSyslog"></a>
 <tt>--log.syslog  <tt>arg</tt> </tt>

If this option is set, then in addition to output being directed to the standard output (or to a specified file, in the case that the command line log.file option was set), log output is also sent to the system logging facility. The  <tt>arg</tt> is the system log facility to use. See syslog for further details.

The value of  <tt>arg</tt> depends on your syslog configuration. In general it will be <tt>user</tt>. Fatal messages are mapped to <tt>crit</tt>, so if  <tt>arg</tt> is <tt>user</tt>, these messages will be logged as <tt>user.crit</tt>. Error messages are mapped to <tt>err</tt>. Warnings are mapped to <tt>warn</tt>. Info messages are mapped to <tt>notice</tt>. Debug messages are mapped to <tt>info</tt>. Trace messages are mapped to <tt>debug</tt>. 



<a name="1CommandLineLoggingHuman"></a>

### Human Readable Logging 

<a name="1CommandLineLoggingLogLevel"></a>
 <tt>--log.level  <tt>level</tt> </tt>

 <tt>--log  <tt>level</tt> </tt>

Allows the user to choose the level of information which is logged by the server. The argument  <tt>level</tt> is specified as a string and can be one of the values listed below. Note that, fatal errors, that is, errors which cause the server to terminate, are always logged irrespective of the log level assigned by the user. The variant <tt>log.level</tt> can be used in configuration files, the variant <tt>log</tt> for command line options.


<ul><li>fatal: Logs errors which cause the server to terminate.</li>
</ul>


Fatal errors generally indicate some inconsistency with the manner in which the server has been coded. Fatal errors may also indicate a problem with the platform on which the server is running. Fatal errors always cause the server to terminate. For example,

<tt>2010-09-20T07:32:12Z [4742] FATAL a http server has already been created</tt>


<ul><li>error: Logs errors which the server has encountered.</li>
</ul>


These errors may not necessarily result in the termination of the server. For example,

<tt>2010-09-17T13:10:22Z [13967] ERROR strange log level 'errors', going to 'warning'</tt>


<ul><li>warning: Provides information on errors encountered by the server, which are not necessarily detrimental to it's continued operation.</li>
</ul>


For example,

<tt>2010-09-20T08:15:26Z [5533] WARNING got corrupted HTTP request 'POS?'</tt>

Note that, setting the log level to warning will also result in all errors to be logged as well.


<ul><li>info: Logs information about the status of the server.</li>
</ul>


For example,

<tt>2010-09-20T07:40:38Z [4998] INFO SimpleVOC ready for business</tt>

Note that, setting the log level to info will also result in all errors and warnings to be logged as well.


<ul><li>debug: Logs all errors, all warnings and debug information.</li>
</ul>


Debug log information is generally useful to find out the state of the server in the case of an error. For example,

<tt>2010-09-17T13:02:53Z [13783] DEBUG opened port 7000 for any</tt>

Note that, setting the log level to debug will also result in all errors, warnings and server status information to be logged as well.


<ul><li>trace: As the name suggests, logs information which may be useful to trace problems encountered with using the server.</li>
</ul>


For example,

<tt>2010-09-20T08:23:12Z [5687] TRACE trying to open port 8000</tt>

Note that, setting the log level to trace will also result in all errors, warnings, status information, and debug information to be logged as well. 



<a name="1CommandLineLoggingLogLineNumber"></a>
 <tt>--log.line-number </tt>

Normally, if an human readable fatal, error, warning or info message is logged, no information about the file and line number is provided. The file and line number is only logged for debug and trace message. This option can be use to always log these pieces of information. 



<a name="1CommandLineLoggingLogPrefix"></a>
 <tt>--log.prefix  <tt>prefix</tt> </tt>

This option is used specify an prefix to logged text. 



<a name="1CommandLineLoggingLogThread"></a>
 <tt>--log.thread </tt>

Whenever log output is generated, the process ID is written as part of the log information. Setting this option appends the thread id of the calling thread to the process id. For example,

<tt>2010-09-20T13:04:01Z [19355] INFO ready for business</tt>

when no thread is logged and

<tt>2010-09-20T13:04:17Z [19371-18446744072487317056] ready for business</tt>

when this command line option is set. 



<a name="1CommandLineLoggingLogFilter"></a>
 <tt>--log.filter  <tt>arg</tt> </tt>

For debug and trace messages, only log those messages originated from the C source file  <tt>arg</tt>. The argument can be used multiple times. 



<a name="1CommandLineLoggingMachine"></a>

### Machine Readable Logging 

<a name="1CommandLineLoggingLogApplication"></a>
 <tt>--log.application  <tt>name</tt> </tt>

Specifies the  <tt>name</tt> of the application which should be logged if this item of information is to be logged. 



<a name="1CommandLineLoggingLogFacility"></a>
 <tt>--log.facility  <tt>name</tt> </tt>

Specifies the name of the server instance which should be logged if this item of information is to be logged. 



<a name="1CommandLineLoggingLogFormat"></a>
 <tt>--log.format  <tt>format</tt> </tt>

If the log output is machine (or machine readable), then this parameter allows you to configure the format of the output. The following placeholders are available:


<ul><li><tt>%A</tt> the application name</li>
<li><tt>%C</tt> the category which caused the output (e.g. FATAL, ERROR, WARNING etc.)</li>
<li><tt>%E</tt> extras</li>
<li><tt>%F</tt> facility</li>
<li><tt>%H</tt> the host name to log</li>
<li><tt>%K</tt> task</li>
<li><tt>%M</tt> message identifier</li>
<li><tt>%P</tt> peg</li>
<li><tt>%S</tt> severity</li>
<li><tt>%T</tt> date/time stamp</li>
<li><tt>%U</tt> measure unit</li>
<li><tt>%V</tt> measure value</li>
<li><tt>%Z</tt> date/time stamp in GMT (zulu)</li>
<li><tt>%f</tt> source code module</li>
<li><tt>%l</tt> source code line</li>
<li><tt>%m</tt> source code method</li>
<li><tt>%p</tt> pid</li>
<li><tt>%s</tt> pthread identifier</li>
<li><tt>%t</tt> tid</li>
<li><tt>%u</tt> user identifier</li>
<li><tt>%x</tt> the actual text</li>
</ul>


The default format is

<tt>%Z;1;%S;%C;%H;%p-%t;%F;%A;%f;%m;%K;%f:%l;%x;%P;%u;%V;%U;%E</tt> 

 



<a name="1CommandLineLoggingLogHostName"></a>
 <tt>--log.hostname  <tt>name</tt> </tt>

Specifies the  <tt>name</tt> of the operating environment (the "hostname") which should be logged if this item of information is to be logged. Note that there is no default hostname. 



<a name="1CommandLineRandom"></a>

## Command-Line Options for Random Numbers 

<a name="1CommandLineRandomGenerator"></a>
 <tt>--random.generator  <tt>arg</tt> </tt>

The argument is an integer (1,2,3 or 4) which sets the manner in which random numbers are generated. The default method (3) is to use the a non-blocking random (or pseudorandom) number generator supplied by the operating system. Specifying an argument of 2, uses a blocking random (or pseudorandom) number generator. Specifying an argument 1 sets a pseudorandom number generator using an implication of the Mersenne Twister MT19937 algorithm. Algorithm 4 is a combination of the blocking random number generator and the Mersenne Twister.

 <tt>--random.no-seed </tt>

By default, the random generator is seeded. Setting this option causes the random number generator not to be seeded. (Seeding the random number generator only occurs if the generator is set to Mersenne, refer to random.generator for details.) 

 


