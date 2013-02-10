# Authentication and Authorisation




<ul><li><a href="DbaManualAuthentication#wiki-1DbaManualAuthenticationIntro">Authentication and Authorisation </a>
<ul><li><a href="DbaManualAuthentication#wiki-1DbaManualAuthenticationCommandLine">Command-Line Options for the Authentication and Authorisation </a></li>
</ul>
</li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementIntro">Introduction to User Management </a> </li>
</ul>


 

<a name="1DbaManualAuthenticationIntro"></a>

## Authentication and Authorisation 

ArangoDB only provides a very simple authentication interface and no authorisation. We plan to add authorisation features in later releases, which will allow the administrator to restrict access to collections and queries to certain users, given them either read or write access.

Currently, you can only secure the access to ArangoDB in an all-or-nothing fashion. The collection <tt>_users</tt> contains all user and the SHA256 of their passwords. A user can be active or inactive. A typical document of this collection is 

    {
      "_id" : "_users/1675886",
      "_rev" : "2147452",
      "_key" : "1675886"
      "active" : true,
      "user" : "admin",
      "password" : "8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918"
    }


<a name="1DbaManualAuthenticationCommandLine"></a>

### Command-Line Options for the Authentication and Authorisation 

 <tt>--server.disable-authentication <tt>value</tt> </tt>

Setting <tt>value</tt> to true will turn off authentication on the server side so all clients can execute any action without authorisation and privilege checks.

The default value is <tt>false</tt>. 

<a name="1UserManagementIntro"></a>

## Introduction to User Management 

ArangoDB provides basic functionality to add, modify and remove database users programmatically. The following functionality is provided by the <tt>users</tt> module and can be used from inside arangosh and arangod.

Please note that this functionality is not available from within the web interface.

<a name="1UserManagementSave"></a>


 <tt> <tt>users</tt>.save( <tt>username</tt>, <tt>passwd</tt>) </tt>

This will create a new ArangoDB user. The username must be a string and contain only the letters a-z (lower or upper case), the digits 0-9, the dash or the underscore symbol.

The password must be given as a string, too, but can be left empty if required.

This method will fail if either the username or the passwords are not specified or given in a wrong format, or there already exists a user with the specified name.

The new user account can only be used after the server is either restarted or the server authentication cache is reloaded (see <a href="group#wiki-#wiki-ArangoShell#wiki-1JSF#wiki-reloadUsers">JSF_reloadUsers</a>).

Note: this function will not work from within the web interface





    arangosh> require("users").save("my-user", "my-secret-password");
    arangosh> require("users").reload();
 

<a name="1UserManagementReplace"></a>


 <tt> <tt>users</tt>.replace( <tt>username</tt>, <tt>passwd</tt>) </tt>

This will update an existing ArangoDB user with a new password.

The username must be a string and contain only the letters a-z (lower or upper case), the digits 0-9, the dash or the underscore symbol. The user must already exist in the database.

The password must be given as a string, too, but can be left empty if required.

This method will fail if either the username or the passwords are not specified or given in a wrong format, or if the specified user cannot be found in the database.

The update is effective only after the server is either restarted or the server authentication cache is reloaded (see <a href="group#wiki-#wiki-ArangoShell#wiki-1JSF#wiki-reloadUsers">JSF_reloadUsers</a>).

Note: this function will not work from within the web interface





    arangosh> require("users").replace("my-user", "my-changed-password");
    arangosh> require("users").reload();
 

<a name="1UserManagementRemove"></a>


 <tt> <tt>users</tt>.remove( <tt>username</tt>, <tt>passwd</tt>) </tt>

Removes an existing ArangoDB user from the database.

The username must be a string and contain only the letters a-z (lower or upper case), the digits 0-9, the dash or the underscore symbol. The user must already exist in the database.

This method will fail if the user cannot be found in the database.

The deletion is effective only after the server is either restarted or the server authentication cache is reloaded (see <a href="group#wiki-#wiki-ArangoShell#wiki-1JSF#wiki-reloadUsers">JSF_reloadUsers</a>).

Note: this function will not work from within the web interface





    arangosh> require("users").remove("my-user");
    arangosh> require("users").reload();
 


