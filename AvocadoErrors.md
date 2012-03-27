# Error codes and meanings

The following errors might be raised when running AvocadoDB:

<ul><li>
0: <tt>no error</tt> No error has occurred.
</li><li>
1: <tt>failed</tt> Will be raised when a general error occurred.
</li><li>
2: <tt>system error</tt> Will be raised when operating system error
occurred.
</li><li>
3: <tt>out of memory</tt> Will be raised when there is a memory
shortage.
</li><li>
4: <tt>internal error</tt> Will be raised when an internal error
occurred.
</li><li>
5: <tt>illegal number</tt> Will be raised when an illegal representation
of a number was given.
</li><li>
6: <tt>numeric overflow</tt> Will be raised when a numeric overflow
occurred.
</li><li>
7: <tt>illegal option</tt> Will be raised when an unknown option was
supplied by the user.
</li><li>
8: <tt>dead process identifier</tt> Will be raised when a PID without a
living process was found.
</li><li>
9: <tt>not implemented</tt> Will be raised when hitting an unimplemented
feature.
</li><li>
400: <tt>bad parameter</tt> Will be raised when the HTTP request does
not fulfill the requirements.
</li><li>
405: <tt>method not supported</tt> Will be raised when an unsupported
HTTP method is used for an operation.
</li><li>
600: <tt>invalid JSON object</tt> Will be raised when a string
representation an JSON object is corrupt.
</li><li>
601: <tt>superfluous URL suffices</tt> Will be raised when the URL
contains superfluous suffices.
</li><li>
1000: <tt>illegal state</tt> Internal error that will be raised when the
datafile is not in the required state.
</li><li>
1001: <tt>illegal shaper</tt> Internal error that will be raised when
the shaper encountered a porblem.
</li><li>
1002: <tt>datafile sealed</tt> Internal error that will be raised when
trying to write to a datafile.
</li><li>
1003: <tt>unknown type</tt> Internal error that will be raised when an
unknown collection type is encountered.
</li><li>
1004: <tt>ready only</tt> Internal error that will be raised when trying
to write to a read-only datafile or collection.
</li><li>
1005: <tt>duplicate identifier</tt> Internal error that will be raised
when a identifier duplicate is detected.
</li><li>
1100: <tt>corrupted datafile</tt> Will be raised when a corruption is
detected in a datafile.
</li><li>
1101: <tt>illegal parameter file</tt> Will be raised if a parameter file
is corrupted.
</li><li>
1102: <tt>corrupted collection</tt> Will be raised when a collection
contains one or more corrupted datafiles.
</li><li>
1103: <tt>mmap failed</tt> Will be raised when the system call mmap
failed.
</li><li>
1104: <tt>filesystem full</tt> Will be raised when the filesystem is
full.
</li><li>
1105: <tt>no journal</tt> Will be raised when a journal cannot be
created.
</li><li>
1106: <tt>cannot create/rename datafile because it ready exists</tt>
Will be raised when the datafile cannot be created or renamed because a
file of the same name already exists.
</li><li>
1107: <tt>database is locked</tt> Will be raised when the database is
locked by a different process.
</li><li>
1108: <tt>cannot create/rename collection because directory ready
exists</tt> Will be raised when the collection cannot be created because
a directory of the same name already exists.
</li><li>
1200: <tt>conflict</tt> Will be raised when updating or deleting a
document and a conflict has been detected.
</li><li>
1201: <tt>wrong path for database</tt> Will be raised when a
non-existing directory was specified as path for the database.
</li><li>
1202: <tt>document not found</tt> Will be raised when a document with a
given identifier or handle is unknown.
</li><li>
1203: <tt>collection not found</tt> Will be raised when a collection
with a given identifier or name is unknown.
</li><li>
1204: <tt>parameter 'collection' not found</tt> Will be raised when the
collection parameter is missing.
</li><li>
1205: <tt>illegal document handle</tt> Will be raised when a document
handle is corrupt.
</li><li>
1206: <tt>maixaml size of journal too small</tt> Will be raised when the
maximal size of the journal is too small.
</li><li>
1207: <tt>duplicate name</tt> Will be raised when a name duplicate is
detected.
</li><li>
1208: <tt>illegal name</tt> Will be raised when an illegal name is
detected.
</li><li>
1209: <tt>no index known</tt> Will be raised when no index is known.
</li><li>
1210: <tt>unique constraint violated</tt> Will be raised when there is a
unique constraint violation.
</li><li>
1211: <tt>geo index violated</tt> Will be raised when a illegale
coordinate is used.
</li><li>
1300: <tt>datafile full</tt> Will be raised when the datafile reaches
its limit.
</li><li>
1500: <tt>query killed</tt> Will be raised when a running query is
killed by an explicit admin command.
</li><li>
1501: <tt>parse error: %s</tt> Will be raised when query is parsed and
is found to be syntactially invalid.
</li><li>
1502: <tt>query is empty</tt> Will be raised when an empty query is
specified.
</li><li>
1503: <tt>query specification invalid</tt> Will be raised when a query
is sent to the server with an incomplete or invalid query specification
structure.
</li><li>
1504: <tt>number '%s' is out of range</tt> Will be raised when a numeric
value inside a query is out of the allowed value range.
</li><li>
1505: <tt>too many joins.</tt> Will be raised when the number of joins
in a query is beyond the allowed value.
</li><li>
1506: <tt>collection name '%s' is invalid</tt> Will be raised when an
invalid collection name is used in the from clause of a query.
</li><li>
1507: <tt>collection alias '%s' is invalid</tt> Will be raised when an
invalid alias name is used for a collection.
</li><li>
1508: <tt>collection alias '%s' is declared multiple times in the same
query</tt> Will be raised when the same alias name is declared multiple
times in the same query's from clause.
</li><li>
1509: <tt>collection alias '%s' is used but was not declared in the from
clause</tt> Will be raised when an alias not declared in the from clause
is used in the query.
</li><li>
1510: <tt>unable to open collection '%s'</tt> Will be raised when one of
the collections referenced in the query was not found.
</li><li>
1511: <tt>geo restriction for alias '%s' is invalid</tt> Will be raised
when a specified geo restriction is invalid.
</li><li>
1512: <tt>no suitable geo index found for geo restriction on '%s'</tt>
Will be raised when a geo restriction was specified but no suitable geo
index is found to resolve it.
</li><li>
1513: <tt>no value specified for declared bind parameter '%s'</tt> Will
be raised when a bind parameter was declared in the query but the query
is being executed with no value for that parameter.
</li><li>
1514: <tt>value for bind parameter '%s' is declared multiple times</tt>
Will be raised when a value gets specified multiple times for the same
bind parameter.
</li><li>
1515: <tt>bind parameter '%s' was not declared in the query</tt> Will be
raised when a value gets specified for an undeclared bind parameter.
</li><li>
1516: <tt>invalid value for bind parameter '%s'</tt> Will be raised when
an invalid value is specified for one of the bind parameters.
</li><li>
1517: <tt>bind parameter number '%s' out of range</tt> Will be specified
when the numeric index for a bind parameter of type

is out of the allowed range.
</li><li>
1518: <tt>usage of unknown function '%s'</tt> Will be raised when an
undefined function is called.
</li><li>
1520: <tt>runtime error in query</tt> Will be raised when a Javascript
runtime error occurs while executing a query.
</li><li>
1521: <tt>limit value '%s' is out of range</tt> Will be raised when a
limit value in the query is outside the allowed range (e. g. when
passing a negative skip value).
</li><li>
1600: <tt>cursor not found</tt> Will be raised when a cursor is
requested via its id but a cursor with that id cannot be found.
</li><li>
1700: <tt>expecting <prefix>/user/<username></tt> TODO
</li><li>
1701: <tt>cannot create user</tt> TODO
</li><li>
1702: <tt>role not found</tt> TODO
</li><li>
1703: <tt>no permission to create user with that role</tt> TODO
</li><li>
1704: <tt>user not found</tt> TODO
</li><li>
1705: <tt>cannot manage password for user</tt> TODO
</li><li>
1706: <tt>expecting POST <prefix>/session</tt> TODO
</li><li>
1707: <tt>expecting GET <prefix>/session/<sid></tt> TODO
</li><li>
1708: <tt>expecting PUT <prefix>/session/<sid>/<method></tt> TODO
</li><li>
1709: <tt>expecting DELETE <prefix>/session/<sid></tt> TODO
</li><li>
1710: <tt>unknown session</tt> TODO
</li><li>
1711: <tt>session has not bound to user</tt> TODO
</li><li>
1712: <tt>cannot login with session</tt> TODO
</li><li>
1713: <tt>expecting GET <prefix>/users</tt> TODO
</li><li>
1714: <tt>expecting /directory/sessionvoc/<token></tt> TODO
</li><li>
1715: <tt>directory server is not configured</tt> TODO
</li><li>
2000: <tt>unknown client error</tt> This error should not happen.
</li><li>
2001: <tt>could not connect to server</tt> Will be raised when the
client could not connect to the server.
</li><li>
2002: <tt>could not write to server</tt> Will be raised when the client
could not write data.
</li><li>
2003: <tt>could not read from server</tt> Will be raised when the client
could not read data.
</li></ul>






