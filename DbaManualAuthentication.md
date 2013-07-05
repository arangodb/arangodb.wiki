# Authentication and Authorisation

 <a href="IndexBitArray">prev</a> | <a href="DbaManual">home</a> | <a href="DbaManualDatafileDebugger">next</a> 
<ul><li><a href="DbaManualAuthentication">Authentication and Authorisation</a>
<ul><li><a href="DbaManualAuthentication#wiki-1DbaManualAuthenticationIntro">Authentication and Authorisation</a>
<ul><li><a href="DbaManualAuthentication#wiki-1DbaManualAuthenticationCommandLine">Command-Line Options for the Authentication and Authorisation</a></li>
</ul>
</li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementIntro">Introduction to User Management</a>
<ul><li><a href="DbaManualAuthentication#wiki-1UserManagementSave">users.save</a></li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementDocument">users.document</a></li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementReplace">users.replace</a></li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementRemove">users.remove</a></li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementReload">users.reload</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1DbaManualAuthenticationIntro"></a>

## Authentication and Authorisation

ArangoDB only provides a very simple authentication interface and no authorisation. We plan to add authorisation features in later releases, which will allow the administrator to restrict access to collections and queries to certain users, given them either read or write access.

Currently, you can only secure the access to ArangoDB in an all-or-nothing fashion. The collection <tt>_users</tt> contains all users and a salted SHA256 hash of their passwords. A user can be active or inactive. A typical document of this collection is



    { 
      "_id" : "_users/1627876", 
      "_rev" : "1627876", 
      "_key" : "1627876", 
      "active" : true, 
      "user" : "root", 
      "password" : "$1$f637061b$95dd7d77d14a3863a40ecc3662e56a34b15bab1ef495181aec744c710adb24b5" 
    }
 

<a name="1DbaManualAuthenticationCommandLine"></a>

### Command-Line Options for the Authentication and Authorisation

 <tt>--server.disable-authentication  <tt>value</tt> </tt>

Setting  <tt>value</tt> to true will turn off authentication on the server side so all clients can execute any action without authorisation and privilege checks.

The default value is <tt>false</tt>. 



<a name="1UserManagementIntro"></a>

## Introduction to User Management

ArangoDB provides basic functionality to add, modify and remove database users programmatically. The following functionality is provided by the <tt>users</tt> module and can be used from inside arangosh and arangod.

Please note that this functionality is not available from within the web interface.

<a name="1UserManagementSave"></a>
 <tt>users.save(<tt>username</tt>,  <tt>passwd</tt>,  <tt>active</tt>,  <tt>extra</tt>) </tt>

This will create a new ArangoDB user. The username must be specified and must not be empty.

The password must be given as a string, too, but can be left empty if required.

If the  <tt>active</tt> attribute is not specified, it defaults to <tt>true</tt>. The  <tt>extra</tt> attribute can be used to save custom data with the user.

This method will fail if either the username or the passwords are not specified or given in a wrong format, or there already exists a user with the specified name.

The new user account can only be used after the server is either restarted or the server authentication cache is <a href="DbaManualAuthentication#wiki-1UserManagementReload">reloaded</a>.

Note: this function will not work from within the web interface



<pre>arangosh&gt; require("org/arangodb/users").save("my-user", "my-secret-password");
arangosh&gt; require("org/arangodb/users").reload();
</pre> 



<a name="1UserManagementDocument"></a>
 <tt>users.document(<tt>username</tt>) </tt>

Fetches an existing ArangoDB user from the database.

This method will fail if the user cannot be found in the database.

Note: this function will not work from within the web interface 



<a name="1UserManagementReplace"></a>
 <tt>users.replace(<tt>username</tt>,  <tt>passwd</tt>,  <tt>active</tt>,  <tt>extra</tt>) </tt>

This will look up an existing ArangoDB user and replace its user data.

The username must be specified, and a user with the specified name must already exist in the database.

The password must be given as a string, too, but can be left empty if required.

If the  <tt>active</tt> attribute is not specified, it defaults to <tt>true</tt>. The  <tt>extra</tt> attribute can be used to save custom data with the user.

This method will fail if either the username or the passwords are not specified or given in a wrong format, or if the specified user cannot be found in the database.

The replace is effective only after the server is either restarted or the server authentication cache is reloaded (see <a href="group#wiki-#wiki-ArangoShell#wiki-1ga54586e9290e557208675f0d409a1ac99">JSF_reloadUsers</a>).

Note: this function will not work from within the web interface



<pre>arangosh&gt; require("org/arangodb/users").replace("my-user", "my-changed-password");
arangosh&gt; require("org/arangodb/users").reload();
</pre> 



<a name="1UserManagementUpdate"></a>
 <tt> <tt>users</tt>.update( <tt>username</tt>,  <tt>passwd</tt>,  <tt>active</tt>,  <tt>extra</tt>) </tt>

This will update an existing ArangoDB user with a new password and other data.

The username must be specified and the user must already exist in the database.

The password must be given as a string, too, but can be left empty if required.

If the  <tt>active</tt> attribute is not specified, the current value saved for the user will not be changed. The same is true for the  <tt>extra</tt> attribute.

This method will fail if either the username or the passwords are not specified or given in a wrong format, or if the specified user cannot be found in the database.

The update is effective only after the server is either restarted or the server authentication cache is reloaded (see <a href="group#wiki-#wiki-ArangoShell#wiki-1ga54586e9290e557208675f0d409a1ac99">JSF_reloadUsers</a>).

Note: this function will not work from within the web interface



<pre>arangosh&gt; require("org/arangodb/users").replace("my-user", "my-secret-password");
arangosh&gt; require("org/arangodb/users").reload();
</pre> 



<a name="1UserManagementRemove"></a>
 <tt>users.remove(<tt>username</tt>,  <tt>passwd</tt>) </tt>

Removes an existing ArangoDB user from the database.

The username must be a string and the specified user must exist in the database.

This method will fail if the user cannot be found in the database.

The deletion is effective only after the server is either restarted or the server authentication cache is <a href="DbaManualAuthentication#wiki-1UserManagementReload">reloaded</a>.

Note: this function will not work from within the web interface



<pre>arangosh&gt; require("org/arangodb/users").remove("my-user");
arangosh&gt; require("org/arangodb/users").reload();
</pre> 



<a name="1UserManagementReload"></a>
 <tt>users.reload()</tt>

Reloads the user authentication data on the server

All user authentication data is loaded by the server once on startup only and is cached after that. When users get added or deleted, a cache flush is required, and this can be performed by called this method.

Note: this function will not work from within the web interface 

 


