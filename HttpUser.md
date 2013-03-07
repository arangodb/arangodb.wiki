# HTTP Interface for User Management

 <a href="HttpSystem">prev</a> | <a href="ImplementorManual">home</a> | <a href="HttpMisc">next</a> 
<ul><li><a href="HttpUser">HTTP Interface for User Management</a>
<ul><li><a href="HttpUser#wiki-1HttpUserIntro">User Management </a>
<ul><li><a href="HttpUser#wiki-1HttpUserSave">POST /_api/user</a></li>
<li><a href="HttpUser#wiki-1HttpUserReplace">PUT /_api/user/username</a></li>
<li><a href="HttpUser#wiki-1HttpUserUpdate">PATCH /_api/user/username</a></li>
<li><a href="HttpUser#wiki-1HttpUserRemove">DELETE /_api/user/username</a></li>
<li><a href="HttpUser#wiki-1HttpUserDocument">GET /_api/user/username</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1HttpUserIntro"></a>

## User Management 

This is an introduction to ArangoDB's Http interface for managing users.

The interface provides a simple means to add, update, and remove users. All users managed through this interface will be stored in the system collection <tt>_users</tt>.

This specialised interface intentionally does not provide all functionality that is available in the regular document REST API.

Operations on users may become more restricted than regular document operations, and extra privilege and security security checks may be introduced in the future for this interface.

<a name="1HttpUserSave"></a>
 <tt>POST /_api/user</tt> - creates user

 <tt>POST /_api/user</tt>

The following data need to be passed in a JSON representation in the body of the POST request:


<ul><li><tt>username</tt>: The name of the user as a string. This is mandatory.</li>
</ul>



<ul><li><tt>passwd</tt>: The user password as a string. If no password is specified, the empty string will be used.</li>
</ul>



<ul><li><tt>active</tt>: an optional flag that specifies whether the user is active. If not specified, this will default to <tt>true</tt>.</li>
</ul>



<ul><li><tt>extra</tt>: an optional JSON object with arbitrary extra data about the user.</li>
</ul>


If the user can be added by the server, the server will respond with <tt>HTTP 201</tt>.

In case of success, the returned JSON object has the following properties:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>false</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>


If the JSON representation is malformed or mandatory data is missing from the request, the server will respond with <tt>HTTP 400</tt>.

The body of the response will contain a JSON object with additional error details. The object has the following attributes:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>true</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>



<ul><li><tt>errorNum</tt>: the server error number</li>
</ul>



<ul><li><tt>errorMessage</tt>: a descriptive error message </li>
</ul>




<a name="1HttpUserReplace"></a>
 <tt>PUT /_api/user</tt> - replaces user

 <tt>PUT /_api/user/<tt>username</tt> </tt>

Replaces the data of an existing user. The name of an existing user must be specified in  <tt>username</tt>.

The following data can to be passed in a JSON representation in the body of the POST request:


<ul><li><tt>passwd</tt>: The user password as a string. Specifying a password is mandatory, but the empty string is allowed for passwords.</li>
</ul>



<ul><li><tt>active</tt>: an optional flag that specifies whether the user is active. If not specified, this will default to <tt>true</tt>.</li>
</ul>



<ul><li><tt>extra</tt>: an optional JSON object with arbitrary extra data about the user.</li>
</ul>


If the user can be replaced by the server, the server will respond with <tt>HTTP 200</tt>.

In case of success, the returned JSON object has the following properties:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>false</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>


If the JSON representation is malformed or mandatory data is missing from the request, the server will respond with <tt>HTTP 400</tt>. If the specified user does not exist, the server will respond with <tt>HTTP 404</tt>.

The body of the response will contain a JSON object with additional error details. The object has the following attributes:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>true</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>



<ul><li><tt>errorNum</tt>: the server error number</li>
</ul>



<ul><li><tt>errorMessage</tt>: a descriptive error message </li>
</ul>




<a name="1HttpUserUpdate"></a>
 <tt>PATCH /_api/user</tt> - updates user

 <tt>PATCH /_api/user/<tt>username</tt> </tt>

Partially updates the data of an existing user. The name of an existing user must be specified in  <tt>username</tt>.

The following data can be passed in a JSON representation in the body of the POST request:


<ul><li><tt>passwd</tt>: The user password as a string. Specifying a password is optional. If not specified, the previously existing value will not be modified.</li>
</ul>



<ul><li><tt>active</tt>: an optional flag that specifies whether the user is active. If not specified, the previously existing value will not be modified.</li>
</ul>



<ul><li><tt>extra</tt>: an optional JSON object with arbitrary extra data about the user. If not specified, the previously existing value will not be modified.</li>
</ul>


If the user can be updated by the server, the server will respond with <tt>HTTP 200</tt>.

In case of success, the returned JSON object has the following properties:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>false</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>


If the JSON representation is malformed or mandatory data is missing from the request, the server will respond with <tt>HTTP 400</tt>. If the specified user does not exist, the server will respond with <tt>HTTP 404</tt>.

The body of the response will contain a JSON object with additional error details. The object has the following attributes:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>true</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>



<ul><li><tt>errorNum</tt>: the server error number</li>
</ul>



<ul><li><tt>errorMessage</tt>: a descriptive error message </li>
</ul>




<a name="1HttpUserRemove"></a>
 <tt>DELETE /_api/user</tt> - removes a user

 <tt>DELETE /_api/user/<tt>username</tt> </tt>

Removes an existing user, identified by  <tt>username</tt>.

If the user can be removed by the server, the server will respond with <tt>HTTP 202</tt>.

In case of success, the returned JSON object has the following properties:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>false</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>


If the JSON representation is malformed or mandatory data is missing from the request, the server will respond with <tt>HTTP 400</tt>. If the specified user does not exist, the server will respond with <tt>HTTP 404</tt>.

The body of the response will contain a JSON object with additional error details. The object has the following attributes:


<ul><li><tt>error</tt>: boolean flag to indicate that an error occurred (<tt>true</tt> in this case)</li>
</ul>



<ul><li><tt>code</tt>: the HTTP status code</li>
</ul>



<ul><li><tt>errorNum</tt>: the server error number</li>
</ul>



<ul><li><tt>errorMessage</tt>: a descriptive error message </li>
</ul>




<a name="1HttpUserDocument"></a>
 <tt>GET /_api/user</tt> - fetches a user

 <tt>GET /_api/user/<tt>username</tt> </tt>

Fetches data about the specified user.

The call will return a JSON document with at least the following attributes on success:


<ul><li><tt>username</tt>: The name of the user as a string.</li>
</ul>



<ul><li><tt>active</tt>: an optional flag that specifies whether the user is active.</li>
</ul>



<ul><li><tt>extra</tt>: an optional JSON object with arbitrary extra data about the user. </li>
</ul>


 


