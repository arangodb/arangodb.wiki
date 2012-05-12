# HTTP Interface for Administration and Monitoring

This is an introduction to AvocadoDB's Http interface for administration and monitoring of the server.

<hr>

<ul><li><a href="HttpSystem">HTTP Interface for Administration and Monitoring</a> <ul><li><a href="HttpSystem#wiki-1HttpSystemLog">GET /_admin/log</a> </li><li><a href="HttpSystem#wiki-1HttpSystemStatus">GET /_admin/status</a> </li><li><a href="HttpSystem#wiki-1HttpSystemConfigDescription">GET /_admin/config/description</a> </li><li><a href="HttpSystem#wiki-1HttpSystemConfigConfiguration">GET /_admin/config/configuration</a> </li><li><a href="HttpSystem#wiki-1HtppSystemUserManagement">Front-End User Management</a> <ul><li><a href="HttpSystem#wiki-1HttpSystemUsers">GET /_admin/user-manager/users</a> </li><li><a href="HttpSystem#wiki-1HttpSystemUserGet">GET /_admin/user-manager/user/user-name</a> </li><li><a href="HttpSystem#wiki-1HttpSystemUserPost">POST /_admin/user-manager/user/user-name</a> </li></ul>
</li><li><a href="HttpSystem#wiki-1HtppSystemSessionManagement">Front-End Session Management</a> <ul><li><a href="HttpSystem#wiki-1HttpSystemSessionGet">POST /_admin/user-manager/session/sid</a> </li><li><a href="HttpSystem#wiki-1HttpSystemSessionPost">POST /_admin/user-manager/session</a> </li><li><a href="HttpSystem#wiki-1HttpSystemSessionLogin">PUT /_admin/user-manager/session/sid/login</a> </li><li><a href="HttpSystem#wiki-1HttpSystemSessionLogout">PUT /_admin/user-manager/session/sid/logout</a> </li><li><a href="HttpSystem#wiki-1HttpSystemSessionPassword">PUT /_admin/user-manager/session/sid/password</a> </li></ul>
</li></ul>
</li></ul>



<hr>

 <a name="1HttpSystemLog"></a>
 <hr>

<em>GET /_admin/log</em> (reads the log information)<hr>



<b>GET /_admin/log</b>

Returns all fatal, error, warning or info log messages.

The returned object contains the attributes:

<ul><li><tt>lid</tt>: a list of log-entry identifiers. Each log message is uniquely identified by its <tt>lid</tt> and the identifiers are in ascending order.</li></ul>


<ul><li><tt>level</tt>: a list of the log-level of the log-entry.</li></ul>


<ul><li><tt>timestamp</tt>: a list of the timestamp as seconds since 1970-01-01 of the log-entry.</li></ul>


<ul><li><tt>text</tt>: a list of the text of the log-entry.</li></ul>


<ul><li><tt>totalAmount</tt>: the total amount of log entries before pagination.</li></ul>


<b>GET /_admin/log?upto=<em>log-level</em></b>

Returns all log entries upto <em>log-level</em>. Note that <em>log-level</em> must be:

<ul><li><tt>fatal</tt> / <tt>0</tt></li><li><tt>error</tt> / <tt>1</tt></li><li><tt>warning</tt> / <tt>2</tt></li><li><tt>info</tt> / <tt>3</tt></li><li><tt>debug</tt> / <tt>4</tt></li></ul>


<b>GET /_admin/log?level=<em>log-level</em></b>

Returns all log entries of <em>log-level</em>. Note that <tt>level=</tt> and <tt>upto=</tt> are mutably exclusive.

<b>GET /_admin/log?size=<em>size</em>&offset=<em>offset</em></b>

Paginates the result. Skip the first <em>offset</em> entries and limit the number of returned log-entries to <em>size</em>.

<b>GET /_admin/log?start=<em>lid</em></b>

Returns all log entries such that their log-entry identifier is greater or equal to <tt>lid</tt>.

<b>GET /_admin/log?sort=<em>direction</em></b>

Sort the log-entries either ascending if <em>direction</em> is <tt>asc</tt>, or descending if it is <tt>desc</tt> according to their <tt>lid</tt>. Note that the <tt>lid</tt> imposes a chronological order.

<b>GET /_admin/log?search=<em>text</em></b>

Only return the log-entries containing the <em>text</em> string. 




<a name="1HttpSystemStatus"></a>
 <hr>

<em>GET /_admin/status</em> (reads the system status)<hr>



<b>GET /_admin/status</b>

The call returns an object with the following attributes:

<ul><li><tt>system.userTime</tt>: Amount of time that this process has been scheduled in user mode, measured in clock ticks divided by sysconf(_SC_CLK_TCK) aka seconds.</li></ul>


<ul><li><tt>system.systemTime</tt>: mount of time that this process has been scheduled in kernel mode, measured in clock ticks divided by sysconf(_SC_CLK_TCK) aka seconds.</li></ul>


<ul><li><tt>system.numberOfThreads</tt>: Number of threads in this process.</li></ul>


<ul><li><tt>system.residentSize</tt>: Resident Set Size: number of pages the process has in real memory. This is just the pages which count toward text, data, or stack space. This does not include pages which have not been demand-loaded in, or which are swapped out.</li></ul>


<ul><li><tt>system.virtualSize</tt>: Virtual memory size in bytes.</li></ul>


<ul><li><tt>system.minorPageFaults</tt>: The number of minor faults the process has made which have not required loading a memory page from disk.</li></ul>


<ul><li><tt>system.majorPageFaults</tt>: The number of major faults the process has made which have required loading a memory page from disk. </li></ul>





<a name="1HttpSystemConfigDescription"></a>
 <hr>

<em>GET /_admin/config/description</em> (reads the configuration desciption)<hr>



<b>GET /_admin/config/desciption</b>

The call returns an object describing the configuration. 




<a name="1HttpSystemConfigConfiguration"></a>
 <hr>

<em>GET /_admin/config/configuration</em> (reads the configuration)<hr>



<b>GET /_admin/config/configuration</b>

The call returns an object containing configuration. 




<a name="1HtppSystemUserManagement"></a>

## Front-End User Management

<a name="1HttpSystemUsers"></a>
 <hr>

<em>GET /_admin/user-manager/users</em> (reads all front-end users)<hr>



<b>GET /_admin/user-manager/users</b>

Returns all user names. The result object contains:

<ul><li><tt>users</tt>: a list of all user names. </li></ul>





<a name="1HttpSystemUserGet"></a>
 <hr>

<em>POST /_admin/user-manager/user</em> (gets a front-end user)<hr>



<b>GET /_admin/user-manager/user/<em>user-name</em></b>

Returns information about the user named <em>user-name</em>.

<ul><li><tt>role</tt>: The role of the user. You should not use the role for permissioning. Use the <tt>rights</tt> instead.</li></ul>


<ul><li><tt>name</tt>: The name of the user. You should not use the name for permissioning. Use the <tt>rights</tt> instead.</li></ul>


<ul><li><tt>rights</tt>: A list of rights. </li></ul>





<a name="1HttpSystemUserPost"></a>
 <hr>

<em>POST /_admin/user-manager/user</em> (creates a front-end user)<hr>



<b>POST /_admin/user-manager/user/<em>user-name</em></b>

Creates a new user named <em>user-name</em>. Expects the following object.

<ul><li><tt>role</tt>: The role of the newly created user.</li></ul>


<ul><li><tt>password</tt>: The password of the user. The password must be a SHA256 hash of the real password.</li></ul>


The server will return a <tt>HTTP 401</tt>, if the current user has no right to create a new user.

If the user was created a LIT{HTTP 200} is returned and the body contains a description of the user, see <tt>GET</tt>. 




<a name="1HtppSystemSessionManagement"></a>

## Front-End Session Management

<a name="1HttpSystemSessionGet"></a>
 <hr>

<em>GET /_admin/user-manager/sessions</em> (reads a front-end session)<hr>



<b>GET /_admin/user-manager/session/<em>sid</em></b>

Returns an object with the following attributes describing the session <em>sid</em>.

<ul><li><tt>sid</tt>: The session identifier.</li></ul>


<ul><li><tt>rights</tt>: A list of rights for the newly created session.</li></ul>


Note that <tt>HTTP 404</tt> is returned, if the session is unknown or expired. 




<a name="1HttpSystemSessionPost"></a>
 <hr>

<em>POST /_admin/user-manager/sessions</em> (creates a front-end session)<hr>



<b>POST /_admin/user-manager/session</b>

Creates a new session. Returns an object with the following attributes.

<ul><li><tt>sid</tt>: The session identifier.</li></ul>


<ul><li><tt>rights</tt>: A list of rights for the newly created session. </li></ul>





<a name="1HttpSystemSessionLogin"></a>
 <hr>

<em>PUT /_admin/user-manager/sessions/.../login</em> (logs in into a front-end session)<hr>



<b>PUT /_admin/user-manager/session/<em>sid</em>/login</b>

Logs an user into an existing session. Expects an object with the following attributes.

<ul><li><tt>user</tt>: The user name.</li></ul>


<ul><li><tt>password</tt>: The password. The password must be a SHA256 hash of the real password. </li></ul>





<a name="1HttpSystemSessionLogout"></a>
 <hr>

<em>PUT /_admin/user-manager/sessions/.../logout</em> (logs out from a front-end session)<hr>



<b>PUT /_admin/user-manager/session/<em>sid</em>/logout</b>

Logs out an user from the existing session. 




<a name="1HttpSystemSessionPassword"></a>
 <hr>

<em>PUT /_admin/user-manager/sessions/.../password</em> (changes the password of a front-end session)<hr>



<b>PUT /_admin/user-manager/session/<em>sid</em>/password</b>

Changes the password of an user. Expects an object with the following attributes.

<ul><li><tt>password</tt>: The password. The password must be a SHA256 hash of the real password. </li></ul>



 


