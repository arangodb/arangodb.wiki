# Error codes and meanings

The following errors might be raised when running AvocadoDB:

<a name="1AvocadoGeneralErrors"></a>
## General errors

<ul><li>
1000: Illegal state.

TODO

</li><li>
1001: Shaper failed.

TODO

</li><li>
1002: Corrupted datafile.

TODO

</li><li>
1003: mmap failed.

TODO

</li><li>
1004: msync failed.

TODO

</li><li>
1005: No journal.

TODO

</li><li>
1006: Datafile sealed.

TODO

</li><li>
1007: Corrupted collection.

TODO

</li><li>
1008: Unknown type.

TODO

</li><li>
1009: Illegal parameter.

TODO

</li><li>
1010: Index exists.

TODO

</li><li>
1011: Conflict.

TODO

</li><li>
1100: Wrong path.

TODO

</li><li>
1101: Cannot rename.

TODO

</li><li>
1102: Write failed.

TODO

</li><li>
1103: Read only.

TODO

</li><li>
1104: Datafile full.

TODO

</li><li>
1105: Filesystem full.

TODO

</li><li>
1106: Read failed.

TODO

</li><li>
1107: File not found.

TODO

</li><li>
1108: File not accessible.

TODO

</li><li>
1200: Document not found.

TODO

</li></ul>


<a name="1AvocadoQueryErrors"></a>
## Query errors

The following errors might be raised during query execution:

<ul><li>
1500: Out of memory.

Will be raised during query execution when a memory allocation request
can not be satisfied.

</li><li>
1501: Query was killed by administrator.

Will be raised when a running query is killed by an explicit admin
command.

</li><li>
1510: Parse error.

Will be raised when query is parsed and is found to be syntactially
invalid.

</li><li>
1511: Query is emtpy / no command specified.

Will be raised when an empty query is specified.

</li><li>
1520: Specified numeric value is out of range.

Will be raised when a numeric value inside a query is out of the allowed
value range.

</li><li>
1521: Specified limit value is out of range.

Will be raised when a limit value in the query is outside the allowed
range (e. g. when passing a negative skip value)

</li><li>
1540: Too many joins.

Will be raised when the number of joins in a query is beyond the allowed
value.

</li><li>
1550: Invalid name for collection.

Will be raised when an invalid collection name is used in the from
clause of a query.

</li><li>
1551: Invalid alias for collection.

Will be raised when an invalid alias name is used for a collection.

</li><li>
1552: Redeclaration of alias within query.

Will be raised when the same alias name is declared multiple times in
the same query's from clause.

</li><li>
1553: Usage of undeclared alias in query.

Will be raised when an alias not declared in the from clause is used in
the query.

</li><li>
1560: Collection not found.

Will be raised when one of the collections referenced in the query was
not found.

</li><li>
1570: Invalid geo restriction specification.

Will be raised when a specified geo restriction is invalid.

</li><li>
1571: No suitable geo index found to resolve query.

Will be raised when a geo restriction was specified but no suitable geo
index is found to resolve it.

</li><li>
1590: No value specified for declared bind parameter.

Will be raised when a bind parameter was declared in the query but the
query is being executed with no value for that parameter.

</li><li>
1591: Redeclaration of same bind parameter value.

Will be raised when a value gets specified multiple times for the same
bind parameter.

</li><li>
1592: Value specified for undeclared bind parameter.

Will be raised when a value gets specified for an undeclared bind
parameter.

</li><li>
1593: Invalid value for bind parameter.

Will be raised when an invalid value is specified for one of the bind
parameters.

</li><li>
1594: Bind parameter number is out of range.

Will be specified when the numeric index for a bind parameter of type
<tt>@n</tt> is out of the allowed range.

</li></ul>






