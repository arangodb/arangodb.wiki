# Naming Conventions in ArangoDB

 <a href="Communication">prev</a> | <a href="ImplementorManual">home</a> | <a href="ImplementorManualArangoErrors">next</a> 


<ul><li><a href="NamingConventions">Naming Conventions in ArangoDB</a>
<ul><li><a href="NamingConventions#wiki-1CollectionNames">Collection Names </a></li>
<li><a href="NamingConventions#wiki-1DocumentKeys">Document Keys </a></li>
<li><a href="NamingConventions#wiki-1AttributeNames">Attribute Names </a> </li>
</ul>
</li>
</ul>


 The following naming conventions should be followed by users when creating collections and documents in ArangoDB.

<a name="1CollectionNames"></a>

## Collection Names 

Users can pick names for their collections as desired, provided the following naming constraints are not violated:


<ul><li>Collection names must only consist of the letters <tt>a</tt> to <tt>z</tt> (both in lower and upper case), the numbers <tt>0</tt> to <tt>9</tt>, the the underscore (<tt>_</tt>), or the dash (<tt>-</tt>) symbol. This also means that any non-ASCII collection names are not allowed.</li>
<li>Collection names must start with a letter (not a number, the underscore or the dash character). Collection names starting with an underscore are considered to be system collections that are for ArangoDB's internal use only. System collection names should not be used by end users for their own collections.</li>
<li>The maximum allowed length of a collection name is 64 bytes.</li>
<li>Collection names are case-sensitive.</li>
</ul>


<a name="1DocumentKeys"></a>

## Document Keys 

Users can define their own keys for documents they save. The document key will be saved along with a document in the <tt>_key</tt> attribute. Users can pick key values as required, provided that the values conform to the following restrictions:
<ul><li>the key must be at least 1 byte and at most 254 bytes long. empty keys are disallowed when specified (though it may be valid to completely omit the <tt>_key</tt> attribute from a document)</li>
<li>it must consist of the letters a-z (lower or upper case), the digits 0-9, the underscore (_), dash (-), or colon (:) characters only
<ul><li>any other characters, especially multi-byte sequences, whitespace or punctuation characters cannot be used inside key values</li>
</ul>
</li>
<li>the key must be unique within the collection it is used</li>
</ul>


Keys are case-sensitive, i.e. <tt>myKey</tt> and <tt>MyKEY</tt> are considered different keys.

Specifiying a document key is optional when creating new documents. If no document key is specified by the user, ArangoDB will create the document key itself as each document is required to have a key.

There are no guarantees about the format and pattern of auto-generated document keys other than the above restrictions. Clients should therefore treat auto-generated document keys as opaque values and not rely on their format.

<a name="1AttributeNames"></a>

## Attribute Names 

Users can pick attribute names for document attributes as desired, provided the following attribute naming constraints are not violated:
<ul><li>Attribute names starting with an underscore are considered to be system attributes for ArangoDB's internal use. Such attribute names are already used by ArangoDB for special purposes, e.g. <tt>_id</tt> is used to contain a document's handle, <tt>_key</tt> is used to contain a document's user-defined key, and <tt>_rev</tt> is used to contain the document's revision number. In edge collections, the <tt>_from</tt> and <tt>_to</tt> attributes are used to reference other documents.More system attributes may be added in the future without further notice so end users should not use attribute names starting with an underscore for their own attributes.</li>
</ul>



<ul><li>Attribute names should not start with the at-mark (<tt>\@</tt>). The at-mark at the start of attribute names is reserved in ArangoDB for future use cases.</li>
<li>Theoretically, attribute names can include punctuation and special characters as desired, provided the name is a valid UTF-8 string. For maximum portability, special characters should be avoided though. For example, attribute names may contain the dot symbol, but the dot has a special meaning in Javascript and also in AQL, so when using such attribute names in one of these languages, the attribute name would need to be quoted by the end user. This will work but requires more work so it might be better to use attribute names which don't require any quoting/escaping in all languages used. This includes languages used by the client (e.g. Ruby, PHP) if the attributes are mapped to object members there.</li>
<li>ArangoDB does not enforce a length limit for attribute names. However, long attribute names may use more memory in result sets etc. Therefore the use of long attribute names is discouraged.</li>
<li>As ArangoDB saves document attribute names separate from the actual document attribute value data, the combined length of all attribute names for a document must fit into an ArangoDB shape structure. The maximum combined names length is variable and depends on the number and data types of attributes used.</li>
<li>Attribute names are case-sensitive.</li>
</ul>



<ul><li>Attributes with empty names (the empty string) and attributes with names that start with an underscore and don't have a special meaning (system attributes) are removed from the document when saving it.When the document is later requested, it will be returned without these attributes. For example, if this document is saved 

    { "a" : 1, "" : 2, "_test" : 3, "b": 4 }
and later requested, it will be returned like this: 

    { "a" : 1, "b": 4 }__~3__ </li>
</ul>



