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


<a name="1UserManagementReplace"></a>


<a name="1UserManagementRemove"></a>



