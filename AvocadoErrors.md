# Error codes and meanings

The following errors might be raised when running AvocadoDB:

<ul><li>
0: <tt>no error</tt> TODO
</li><li>
1: <tt>failed</tt> TODO
</li><li>
2: <tt>system error</tt> TODO
</li><li>
3: <tt>out of memory</tt> TODO
</li><li>
4: <tt>internal error</tt> TODO
</li><li>
5: <tt>illegal number</tt> TODO
</li><li>
6: <tt>numeric overflow</tt> TODO
</li><li>
7: <tt>illegal option</tt> TODO
</li><li>
8: <tt>dead process identifier</tt> TODO
</li><li>
9: <tt>open/create file failed</tt> TODO
</li><li>
10: <tt>write failed</tt> TODO
</li><li>
11: <tt>lock failed</tt> TODO
</li><li>
12: <tt>unlock failed</tt> TODO
</li><li>
1000: <tt>illegal state</tt> TODO
</li><li>
1001: <tt>illegal shaper</tt> TODO
</li><li>
1002: <tt>corrupted datafile</tt> TODO
</li><li>
1003: <tt>mmap failed</tt> TODO
</li><li>
1004: <tt>msync failed</tt> TODO
</li><li>
1005: <tt>no journal</tt> TODO
</li><li>
1006: <tt>datafile sealed</tt> TODO
</li><li>
1007: <tt>corrupted collection</tt> TODO
</li><li>
1008: <tt>unknown type</tt> TODO
</li><li>
1009: <tt>illegal parameter</tt> TODO
</li><li>
1010: <tt>index exists</tt> TODO
</li><li>
1011: <tt>conflict</tt> TODO
</li><li>
1100: <tt>wrong path</tt> TODO
</li><li>
1101: <tt>cannot rename</tt> TODO
</li><li>
1102: <tt>write failed</tt> TODO
</li><li>
1103: <tt>ready only</tt> TODO
</li><li>
1104: <tt>datafile full</tt> TODO
</li><li>
1105: <tt>filesystem full</tt> TODO
</li><li>
1106: <tt>read failed</tt> TODO
</li><li>
1107: <tt>file not found</tt> TODO
</li><li>
1108: <tt>file not accessible</tt> TODO
</li><li>
1200: <tt>document not found</tt> Will be raised when a doucment with a
given identifier or handle is unknown.
</li><li>
1201: <tt>collection not found</tt> Will be raised when a collection
with a given identifier or name is unknown.
</li><li>
1202: <tt>parameter collection not found</tt> Will be raised when the
collection parameter is missing.
</li><li>
1203: <tt>document altered</tt> Will be raised when a document has been
altered and a change would result in a conflict.
</li><li>
1204: <tt>illegal document handle</tt> Will be raised when a document
handle is corrupt.
</li><li>
1205: <tt>collection already exists</tt> Will be raised when a
collection with a given identifier or name already exists.
</li><li>
1500: <tt>out of memory</tt> Will be raised during query execution when
a memory allocation request can not be satisfied.
</li><li>
1501: <tt>query killed</tt> Will be raised when a running query is
killed by an explicit admin command.
</li><li>
1510: <tt>parse error: %s</tt> Will be raised when query is parsed and
is found to be syntactially invalid.
</li><li>
1511: <tt>query is empty</tt> Will be raised when an empty query is
specified.
</li><li>
1512: <tt>query specification invalid</tt> Will be raised when a query
is sent to the server with an incomplete or invalid query specification
structure.
</li><li>
1520: <tt>number '%s' is out of range</tt> Will be raised when a numeric
value inside a query is out of the allowed value range.
</li><li>
1521: <tt>limit value '%s' is out of range</tt> Will be raised when a
limit value in the query is outside the allowed range (e. g. when
passing a negative skip value).
</li><li>
1540: <tt>too many joins.</tt> Will be raised when the number of joins
in a query is beyond the allowed value.
</li><li>
1550: <tt>collection name '%s' is invalid</tt> Will be raised when an
invalid collection name is used in the from clause of a query.
</li><li>
1551: <tt>collection alias '%s' is invalid</tt> Will be raised when an
invalid alias name is used for a collection.
</li><li>
1552: <tt>collection alias '%s' is declared multiple times in the same
query</tt> Will be raised when the same alias name is declared multiple
times in the same query's from clause.
</li><li>
1553: <tt>collection alias '%s' is used but was not declared in the from
clause</tt> Will be raised when an alias not declared in the from clause
is used in the query.
</li><li>
1560: <tt>unable to open collection '%s'</tt> Will be raised when one of
the collections referenced in the query was not found.
</li><li>
1570: <tt>geo restriction for alias '%s' is invalid</tt> Will be raised
when a specified geo restriction is invalid.
</li><li>
1571: <tt>no suitable geo index found for geo restriction on '%s'</tt>
Will be raised when a geo restriction was specified but no suitable geo
index is found to resolve it.
</li><li>
1590: <tt>no value specified for declared bind parameter '%s'</tt> Will
be raised when a bind parameter was declared in the query but the query
is being executed with no value for that parameter.
</li><li>
1591: <tt>value for bind parameter '%s' is declared multiple times</tt>
Will be raised when a value gets specified multiple times for the same
bind parameter.
</li><li>
1592: <tt>bind parameter '%s' was not declared in the query</tt> Will be
raised when a value gets specified for an undeclared bind parameter.
</li><li>
1593: <tt>invalid value for bind parameter '%s'</tt> Will be raised when
an invalid value is specified for one of the bind parameters.
</li><li>
1594: <tt>bind parameter number '%s' out of range</tt> Will be specified
when the numeric index for a bind parameter of type

is out of the allowed range.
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
</li><li>
3000: <tt>method not supported</tt> Will be raised when an unsupported
HTTP method is used for an operation.
</li></ul>






