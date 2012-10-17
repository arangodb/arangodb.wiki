# Naming Conventions in ArangoDB

The following naming conventions should be followed by users when creating collections and documents in ArangoDB.

<a name="1CollectionNames"></a>

## Collection names

Users can pick names for their collections as desired, provided the following naming constraints are not violated:

<ul><li>Collection names must only consist of the letters <tt>a</tt> to <tt>z</tt> (both in lower and upper case), the numbers <tt>0</tt> to <tt>9</tt>, the the underscore (<tt>_</tt>), or the dash (<tt>-</tt>) symbol. This also means that any non-ASCII collection names are not allowed.</li></ul>


<ul><li>Regular collection names must start with either a letter or a number, and not with the underscore or the dash symbol. Collection names starting with either an underscore or a dash are considered to be system collections that are for ArangoDB's internal use only. System collection names should not be used by end users for their own collections.</li></ul>


<ul><li>The maximum allowed length of a collection name is 64 bytes.</li></ul>


<ul><li>Collection names are case-sensitive.</li></ul>


<a name="1AttributeNames"></a>

## Attribute names

Users can pick attribute names for document keys as desired, provided the following attribute naming constraints are not violated:

<ul><li>Attribute names starting with an underscore are considered to be system attributes for ArangoDB's internal use. Such attribute names are already used by ArangoDB for special purposes, e.g. <tt>_id</tt> is used to contain a document's id, <tt>_rev</tt> is used to contain the revision number, and the <tt>_from</tt> and <tt>_to</tt> attributes are used within edge collections. More system attributes may be added in the future without further notice so end users should not use attribute names starting with an underscore for their own attributes.</li></ul>


<ul><li>Attribute names should not start with the at-mark (<tt>@</tt>). The at-mark at the start of attribute names is reserved in ArangoDB for future use cases.</li></ul>


<ul><li>Theoretically, attribute names can include punctuation and special characters as desired, provided the name is a valid UTF-8 string. For maximum portability, special characters should be avoided though. For example, attribute names may contain the dot symbol, but the dot has a special meaning in Javascript and also in AQL, so when using such attribute names in one of these languages, the attribute name would need to be quoted by the end user. This will work but requires more work so it might be better to use attribute names which don't require any quoting/escaping in all languages used. This includes languages used by the client (e.g. Ruby, PHP) if the attributes are mapped to object members there.</li></ul>


<ul><li>ArangoDB does not enforce a length limit for attribute names. However, long attribute names may use more memory in result sets etc. Therefore the use of long attribute names is discouraged.</li></ul>


<ul><li>As ArangoDB saves document attribute names separate from the actual document attribute value data, the combined length of all attribute names for a document must fit into an ArangoDB shape structure. The maximum combined names length is variable and depends on the number and data types of attributes used.</li></ul>


<ul><li>Attribute names are case-sensitive. </li></ul>



