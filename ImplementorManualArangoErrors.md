# Error codes and meanings

 <a href="NamingConventions">prev</a> | <a href="ImplementorManual">home</a> | next 


<ul><li><a href="ImplementorManualArangoErrors">Error codes and meanings</a> </li>
</ul>


 

The following errors might be raised when running ArangoDB:


<ul><li>0: <tt>no error</tt> No error has occurred.</li>
<li>1: <tt>failed</tt> Will be raised when a general error occurred.</li>
<li>2: <tt>system error</tt> Will be raised when operating system error occurred.</li>
<li>3: <tt>out of memory</tt> Will be raised when there is a memory shortage.</li>
<li>4: <tt>internal error</tt> Will be raised when an internal error occurred.</li>
<li>5: <tt>illegal number</tt> Will be raised when an illegal representation of a number was given.</li>
<li>6: <tt>numeric overflow</tt> Will be raised when a numeric overflow occurred.</li>
<li>7: <tt>illegal option</tt> Will be raised when an unknown option was supplied by the user.</li>
<li>8: <tt>dead process identifier</tt> Will be raised when a PID without a living process was found.</li>
<li>9: <tt>not implemented</tt> Will be raised when hitting an unimplemented feature.</li>
<li>10: <tt>bad parameter</tt> Will be raised when the parameter does not fulfill the requirements.</li>
<li>11: <tt>forbidden</tt> Will be raised when you are missing permission for the operation.</li>
<li>12: <tt>out of memory in mmap</tt> Will be raised when there is a memory shortage.</li>
<li>13: <tt>csv is corrupt</tt> Will be raised when encountering a corrupt csv line.</li>
<li>14: <tt>file not found</tt> Will be raised when a file is not found.</li>
<li>15: <tt>cannot write file</tt> Will be raised when a file cannot be written.</li>
<li>16: <tt>cannot overwrite file</tt> Will be raised when an attempt is made to overwrite an existing file.</li>
<li>17: <tt>type error</tt> Will be raised when a type error is unencountered.</li>
<li>18: <tt>lock timeout</tt> Will be raised when there's a timeout waiting for a lock.</li>
<li>400: <tt>bad parameter</tt> Will be raised when the HTTP request does not fulfill the requirements.</li>
<li>403: <tt>forbidden</tt> Will be raised when the operation is forbidden.</li>
<li>404: <tt>not found</tt> Will be raised when an URI is unknown.</li>
<li>405: <tt>method not supported</tt> Will be raised when an unsupported HTTP method is used for an operation.</li>
<li>500: <tt>internal server error</tt> Will be raised when an internal server is encountered.</li>
<li>600: <tt>invalid JSON object</tt> Will be raised when a string representation of a JSON object is corrupt.</li>
<li>601: <tt>superfluous URL suffices</tt> Will be raised when the URL contains superfluous suffices.</li>
<li>1000: <tt>illegal state</tt> Internal error that will be raised when the datafile is not in the required state.</li>
<li>1001: <tt>illegal shaper</tt> Internal error that will be raised when the shaper encountered a porblem.</li>
<li>1002: <tt>datafile sealed</tt> Internal error that will be raised when trying to write to a datafile.</li>
<li>1003: <tt>unknown type</tt> Internal error that will be raised when an unknown collection type is encountered.</li>
<li>1004: <tt>read only</tt> Internal error that will be raised when trying to write to a read-only datafile or collection.</li>
<li>1005: <tt>duplicate identifier</tt> Internal error that will be raised when a identifier duplicate is detected.</li>
<li>1006: <tt>datafile unreadable</tt> Internal error that will be raised when the datafile is unreadable.</li>
<li>1100: <tt>corrupted datafile</tt> Will be raised when a corruption is detected in a datafile.</li>
<li>1101: <tt>illegal parameter file</tt> Will be raised if a parameter file is corrupted.</li>
<li>1102: <tt>corrupted collection</tt> Will be raised when a collection contains one or more corrupted datafiles.</li>
<li>1103: <tt>mmap failed</tt> Will be raised when the system call mmap failed.</li>
<li>1104: <tt>filesystem full</tt> Will be raised when the filesystem is full.</li>
<li>1105: <tt>no journal</tt> Will be raised when a journal cannot be created.</li>
<li>1106: <tt>cannot create/rename datafile because it already exists</tt> Will be raised when the datafile cannot be created or renamed because a file of the same name already exists.</li>
<li>1107: <tt>database is locked</tt> Will be raised when the database is locked by a different process.</li>
<li>1108: <tt>cannot create/rename collection because directory already exists</tt> Will be raised when the collection cannot be created because a directory of the same name already exists.</li>
<li>1109: <tt>msync failed</tt> Will be raised when the system call msync failed.</li>
<li>1200: <tt>conflict</tt> Will be raised when updating or deleting a document and a conflict has been detected.</li>
<li>1201: <tt>wrong path for database</tt> Will be raised when a non-existing directory was specified as path for the database.</li>
<li>1202: <tt>document not found</tt> Will be raised when a document with a given identifier or handle is unknown.</li>
<li>1203: <tt>collection not found</tt> Will be raised when a collection with a given identifier or name is unknown.</li>
<li>1204: <tt>parameter 'collection' not found</tt> Will be raised when the collection parameter is missing.</li>
<li>1205: <tt>illegal document handle</tt> Will be raised when a document handle is corrupt.</li>
<li>1206: <tt>maixmal size of journal too small</tt> Will be raised when the maximal size of the journal is too small.</li>
<li>1207: <tt>duplicate name</tt> Will be raised when a name duplicate is detected.</li>
<li>1208: <tt>illegal name</tt> Will be raised when an illegal name is detected.</li>
<li>1209: <tt>no suitable index known</tt> Will be raised when no suitable index for the query is known.</li>
<li>1210: <tt>unique constraint violated</tt> Will be raised when there is a unique constraint violation.</li>
<li>1211: <tt>geo index violated</tt> Will be raised when a illegale coordinate is used.</li>
<li>1212: <tt>index not found</tt> Will be raised when an index with a given identifier is unknown.</li>
<li>1213: <tt>cross collection request not allowed</tt> Will be raised when a cross-collection is requested.</li>
<li>1214: <tt>illegal index handle</tt> Will be raised when a index handle is corrupt.</li>
<li>1215: <tt>cap constraint already defined</tt> Will be raised when a cap constraint was already defined.</li>
<li>1216: <tt>document too large</tt> Will be raised when the document cannot fit into any datafile because of it is too large.</li>
<li>1217: <tt>collection must be unloaded</tt> Will be raised when a collection should be unloaded, but has a different status.</li>
<li>1218: <tt>collection type invalid</tt> Will be raised when an invalid collection type is used in a request.</li>
<li>1219: <tt>validator failed</tt> Will be raised when the validation of an attribute of a structure failed.</li>
<li>1220: <tt>parser failed</tt> Will be raised when the parsing of an attribute of a structure failed.</li>
<li>1221: <tt>illegal document key</tt> Will be raised when a document key is corrupt.</li>
<li>1222: <tt>unexpected document key</tt> Will be raised when a user-defined document key is supplied for collections with auto key generation.</li>
<li>1223: <tt>index needs resizing</tt> Will be raised when an index is full and should be resized to contain more data.</li>
<li>1224: <tt>database directory not writable</tt> Will be raised when the database directory is not writable for the current user.</li>
<li>1225: <tt>out of keys</tt> Will be raised when a key generator runs out of keys.</li>
<li>1226: <tt>missing document key</tt> Will be raised when a document key is missing.</li>
<li>1227: <tt>invalid document type</tt> Will be raised when there is an attempt to create a document with an invalid type.</li>
<li>1300: <tt>datafile full</tt> Will be raised when the datafile reaches its limit.</li>
<li>1500: <tt>query killed</tt> Will be raised when a running query is killed by an explicit admin command.</li>
<li>1501: <tt>%s</tt> Will be raised when query is parsed and is found to be syntactially invalid.</li>
<li>1502: <tt>query is empty</tt> Will be raised when an empty query is specified.</li>
<li>1503: <tt>runtime error '%s'</tt> Will be raised when a runtime error is caused by the query.</li>
<li>1504: <tt>number out of range</tt> Will be raised when a number is outside the expected range.</li>
<li>1510: <tt>variable name '%s' has an invalid format</tt> Will be raised when an invalid variable name is used.</li>
<li>1511: <tt>variable '%s' is assigned multiple times</tt> Will be raised when a variable gets re-assigned in a query.</li>
<li>1512: <tt>unknown variable '%s'</tt> Will be raised when an unknown variable is used or the variable is undefined the context it is used.</li>
<li>1521: <tt>unable to read-lock collection %s</tt> Will be raised when a read lock on the collection cannot be acquired.</li>
<li>1522: <tt>too many collections</tt> Will be raised when the number of collections in a query is beyond the allowed value.</li>
<li>1530: <tt>document attribute '%s' is assigned multiple times</tt> Will be raised when a document attribute is re-assigned.</li>
<li>1540: <tt>usage of unknown function '%s()'</tt> Will be raised when an undefined function is called.</li>
<li>1541: <tt>invalid number of arguments for function '%s()'</tt> Will be raised when the number of arguments used in a function call does not match the expected number of arguments for the function.</li>
<li>1542: <tt>invalid argument type used in call to function '%s()'</tt> Will be raised when the type of an argument used in a function call does not match the expected argument type.</li>
<li>1543: <tt>invalid regex argument value used in call to function '%s()'</tt> Will be raised when an invalid regex argument value is used in a call to a function that expects a regex.</li>
<li>1550: <tt>invalid structure of bind parameters</tt> Will be raised when the structure of bind parameters passed has an unexpected format.</li>
<li>1551: <tt>no value specified for declared bind parameter '%s'</tt> Will be raised when a bind parameter was declared in the query but the query is being executed with no value for that parameter.</li>
<li>1552: <tt>bind parameter '%s' was not declared in the query</tt> Will be raised when a value gets specified for an undeclared bind parameter.</li>
<li>1553: <tt>bind parameter '%s' has an invalid value or type</tt> Will be raised when a bind parameter has an invalid value or type.</li>
<li>1560: <tt>invalid logical value</tt> Will be raised when a non-boolean value is used in a logical operation.</li>
<li>1561: <tt>invalid arithmetic value</tt> Will be raised when a non-numeric value is used in an arithmetic operation.</li>
<li>1562: <tt>division by zero</tt> Will be raised when there is an attempt to divide by zero.</li>
<li>1563: <tt>list expected</tt> Will be raised when a non-list operand is used for an operation that expects a list argument operand.</li>
<li>1569: <tt>FAIL(%s) called</tt> Will be raised when the function FAIL() is called from inside a query.</li>
<li>1570: <tt>no suitable geo index found for geo restriction on '%s'</tt> Will be raised when a geo restriction was specified but no suitable geo index is found to resolve it.</li>
<li>1571: <tt>no suitable fulltext index found for fulltext query on '%s'</tt> Will be raised when a fulltext query is performed on a collection without a suitable fulltext index.</li>
<li>1580: <tt>invalid user function name</tt> Will be raised when a user function with an invalid name is registered.</li>
<li>1581: <tt>invalid user function code</tt> Will be raised when a user function is registered with invalid code.</li>
<li>1582: <tt>user function '%s()' not found</tt> Will be raised when a user function is accessed but not found.</li>
<li>1600: <tt>cursor not found</tt> Will be raised when a cursor is requested via its id but a cursor with that id cannot be found.</li>
<li>1650: <tt>internal transaction error</tt> Will be raised when a wrong usage of transactions is detected. this is an internal error and indicates a bug in ArangoDB.</li>
<li>1651: <tt>nested transactions detected</tt> Will be raised when transactions are nested.</li>
<li>1652: <tt>unregistered collection used in transaction</tt> Will be raised when a collection is used in the middle of a transaction but was not registered at transaction start.</li>
<li>1653: <tt>disallowed operation inside transaction</tt> Will be raised when a disallowed operation is carried out in a transaction.</li>
<li>1700: <tt>invalid user name</tt> Will be raised when an invalid user name is used</li>
<li>1701: <tt>invalid password</tt> Will be raised when an invalid password is used</li>
<li>1702: <tt>duplicate user</tt> Will be raised when a user name already exists</li>
<li>1703: <tt>user not found</tt> Will be raised when a user name is updated that does not exist</li>
<li>1750: <tt>application not found</tt> Will be raised when an application is not found or not present in the specified version.</li>
<li>1751: <tt>invalid application name</tt> Will be raised when an invalid application name is specified.</li>
<li>1752: <tt>invalid mount</tt> Will be raised when an invalid mount is specified.</li>
<li>1753: <tt>application download failed</tt> Will be raised when an application download from the central repository failed.</li>
<li>1800: <tt>invalid key declaration</tt> Will be raised when an invalid key specification is passed to the server</li>
<li>1801: <tt>key already exists</tt> Will be raised when a key is to be created that already exists</li>
<li>1802: <tt>key not found</tt> Will be raised when the specified key is not found</li>
<li>1803: <tt>key is not unique</tt> Will be raised when the specified key is not unique</li>
<li>1804: <tt>key value not changed</tt> Will be raised when updating the value for a key does not work</li>
<li>1805: <tt>key value not removed</tt> Will be raised when deleting a key/value pair does not work</li>
<li>1806: <tt>missing value</tt> Will be raised when the value is missing</li>
<li>1901: <tt>invalid graph</tt> Will be raised when an invalid name is passed to the server</li>
<li>1902: <tt>could not create graph</tt> Will be raised when an invalid name, vertices or edges is passed to the server</li>
<li>1903: <tt>invalid vertex</tt> Will be raised when an invalid vertex id is passed to the server</li>
<li>1904: <tt>could not create vertex</tt> Will be raised when the vertex could not be created</li>
<li>1905: <tt>could not change vertex</tt> Will be raised when the vertex could not be changed</li>
<li>1906: <tt>invalid edge</tt> Will be raised when an invalid edge id is passed to the server</li>
<li>1907: <tt>could not create edge</tt> Will be raised when the edge could not be created</li>
<li>1908: <tt>could not change edge</tt> Will be raised when the edge could not be changed</li>
<li>1951: <tt>invalid session</tt> Will be raised when an invalid session id is passed to the server</li>
<li>1952: <tt>could not create session</tt> Will be raised when the session could not be created</li>
<li>1953: <tt>could not change session</tt> Will be raised when session data could not be changed</li>
<li>1961: <tt>invalid form</tt> Will be raised when an invalid form id is passed to the server</li>
<li>1962: <tt>could not create form</tt> Will be raised when the form could not be created</li>
<li>1963: <tt>could not change form</tt> Will be raised when form data could not be changed</li>
<li>2000: <tt>unknown client error</tt> This error should not happen.</li>
<li>2001: <tt>could not connect to server</tt> Will be raised when the client could not connect to the server.</li>
<li>2002: <tt>could not write to server</tt> Will be raised when the client could not write data.</li>
<li>2003: <tt>could not read from server</tt> Will be raised when the client could not read data.</li>
<li>3100: <tt>priority queue insert failure</tt> Will be raised when an attempt to insert a document into a priority queue index fails for some reason.</li>
<li>3110: <tt>priority queue remove failure</tt> Will be raised when an attempt to remove a document from a priority queue index fails for some reason.</li>
<li>3111: <tt>priority queue remove failure - item missing in index</tt> Will be raised when an attempt to remove a document from a priority queue index fails when document can not be located within the index.</li>
<li>3112: <tt>(non-unique) hash index insert failure - document duplicated in index</tt> Will be raised when an attempt to insert a document into a non-unique hash index fails due to the fact that document is duplicated within that index.</li>
<li>3113: <tt>(non-unique) skiplist index insert failure - document duplicated in index</tt> Will be raised when an attempt to insert a document into a non-unique skiplist index fails due to the fact that document is duplicated within that index.</li>
<li>3200: <tt>hash index insertion warning - attribute missing in document</tt> Will be raised when an attempt to insert a document into a hash index is caused by the document not having one or more attributes which are required by the hash index.</li>
<li>3202: <tt>hash index update warning - attribute missing in revised document</tt> Will be raised when an attempt to update a document results in the revised document not having one or more attributes which are required by the hash index.</li>
<li>3211: <tt>hash index remove failure - item missing in index</tt> Will be raised when an attempt to remove a document from a hash index fails when document can not be located within that index.</li>
<li>3300: <tt>skiplist index insertion warning - attribute missing in document</tt> Will be raised when an attempt to insert a document into a skiplist index is caused by in the document not having one or more attributes which are required by the skiplist index.</li>
<li>3302: <tt>skiplist index update warning - attribute missing in revised document</tt> Will be raised when an attempt to update a document results in the revised document not having one or more attributes which are required by the skiplist index.</li>
<li>3304: <tt>skiplist index insertion warning - CAS failure while attempting to insert document</tt> Will be raised when an attempt to insert a document into a skiplist index fails due to repeated CAS failures/clashes.</li>
<li>3311: <tt>skiplist index remove failure - item missing in index</tt> Will be raised when an attempt to remove a document from a skiplist index fails when document can not be located within that index.</li>
<li>3313: <tt>skiplist index remove warning - CAS failure while attempting to remove document</tt> Will be raised when an attempt to remove a document into a skiplist index fails due to repeated CAS failures/clashes.</li>
<li>3400: <tt>bitarray index insertion warning - attribute missing in document</tt> Will be raised when an attempt to insert a document into a bitarray index is caused by in the document not having one or more attributes which are required by the bitarray index.</li>
<li>3402: <tt>bitarray index update warning - attribute missing in revised document</tt> Will be raised when an attempt to update a document results in the revised document not having one or more attributes which are required by the bitarray index.</li>
<li>3411: <tt>bitarray index remove failure - item missing in index</tt> Will be raised when an attempt to remove a document from a bitarray index fails when document can not be located within that index.</li>
<li>3413: <tt>bitarray index insert failure - document attribute value unsupported in index</tt> Will be raised when an attempt to insert a document into a bitarray index fails due to the fact that one or more values for an index attribute is not supported within that index.</li>
<li>3415: <tt>bitarray index creation failure - one or more index attributes are duplicated.</tt> Will be raised when an attempt to create an index with two or more index attributes repeated.</li>
<li>3417: <tt>bitarray index creation failure - one or more index attribute values are duplicated.</tt> Will be raised when an attempt to create an index with two or more index attribute values repeated.</li>
<li>10000: <tt>element not inserted into structure, because key already exists</tt> Will be returned if the element was not insert because the key already exists.</li>
<li>10001: <tt>element not inserted into structure, because it already exists</tt> Will be returned if the element was not insert because it already exists.</li>
<li>10002: <tt>key not found in structure</tt> Will be returned if the key was not found in the structure.</li>
<li>10003: <tt>element not found in structure</tt> Will be returned if the element was not found in the structure. </li>
</ul>



