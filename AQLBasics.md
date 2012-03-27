# Query language basics

Queries can be used to extract arbitrary data from one or multiple collections. A query needs to be composed in the Avocado Query Language (AQL).

The purpose of AQL is somewhat similar to SQL, but the language has notable differences to SQL. This means that AQL queries cannot be run in an SQL database and vice versa.

<a name="1AqlBasics"></a>

## Language basics

AQL consists mainly of keywords, names, literals, compound types, and operators.

An example AQL query looks like this:

    SELECT { name: u.name } FROM users u WHERE u.name == 'Fox'


<a name="1AqlKeywords"></a>

### Keywords

For example, the terms <tt>SELECT</tt>, <tt>FROM</tt>, <tt>JOIN</tt>, and <tt>WHERE</tt> are keywords. Keywords have a special meaning in the language and are used by the language parser to uniquely identify the meaning of a query part.

Keywords can only be used at certains locations of a query and must not be used at others. For example, it is not possible to use a keyword as a collection or attribute name.

Keywords are case-insensitive, meaning they can be specified in lower or upper case in queries.

In this documentation, all keywords are written in upper case to make them distinguishable from the rest of the definitions.

<a name="1AqlNames"></a>

### Names

In general, names are used to identify objects (collections, attributes, functions in queries.

The maximum length of any name is 64 bytes. All names are case-sensitive.

Keywords must not be used as names. Instead, if a reserved keyword should be as used a query, the name must be enclosed in backticks. Enclosing a name in backticks allows to use otherwise-reserved words as names, e.g. <tt>`select`</tt>.

<a name="1AqlCollectionNames"></a>

#### Collection names and aliases

All collections to be used in a query need to be specified. When specified, the original collection name and a mandatory alias must be specified for each collection used. The alias can be any (unquoted) string, as long as it is unique within the context of the query. This means the same alias cannot be declared multiple times in the same query.

Allowed characters in collection names are the letters <tt>a</tt> to <tt>z</tt> (both in lower and upper case) and the numbers <tt>0</tt> to <tt>9</tt> and the the underscore (<tt>_</tt>) symbol. A collection name must start with either a letter or a number, but not with an underscore.

Allowed characters in aliases are the letters <tt>a</tt> to <tt>z</tt> (both in lower and upper case), the numbers <tt>0</tt> to <tt>9</tt> and the underscore (<tt>_</tt>) symbol. An alias must not start with a number. If an alias starts with the underscore character, it must also contain at least one letter (a-z or A-Z).

    users u
    locations locs
    visitors v
    `select` s
    `select` `select`


<a name="1AqlAttributeNames"></a>

#### Attribute names

When referring to attributes of documents from a collection, the fully qualified (i.e. aliased) name must always be used. It is not valid to use an attribute name without the collection alias. The following examples are all valid fully qualified attribute names:

    u.name
    u.age
    locs.longitude
    v.when
    u.name.first


whereas the following examples are all invalid because the attribute names are not fully qualified:

    name
    username
    firstname


<a name="1AqlTypes"></a>

### Data types

The following data types exist in AQL:<ul><li><tt>undefined</tt>: an unknown value</li><li><tt>null</tt>: an empty value</li><li>bool: boolean value with possible values <tt>false</tt> and <tt>true</tt></li><li>number: signed (real) numbers</li><li>strings: UTF-8 encoded text values</li><li>lists: sequences of values, referred to by their positions</li><li>documents: sequences of values, referred to by their names</li></ul>


<a name="1AqlLiterals"></a>

### Literals

Literals are fixed values in queries. There are<ul><li><tt>undefined</tt></li><li><tt>null</tt></li><li>the boolean literals <tt>true</tt> and <tt>false</tt></li><li>numeric</li><li>string literals.</li></ul>


<a name="1AqlLiteralsSpecial"></a>

#### Special values

There is a special predefined literal for expressing an unknown value (<tt>undefined</tt>). Using the <tt>undefined</tt> value in any context of a query will also produce a result of type <tt>undefined</tt>. Many of AQL's operators will also produce a value of <tt>undefined</tt> when the operation cannot be processed or would have an undefined result (e.g. division by zero). <tt>undefined</tt> is also returned when accessing a non-existing attribute in a document. Comparing <tt>undefined</tt> to itself will also return <tt>undefined</tt>.

The other predefined literals are <tt>null</tt> for an empty value, and the boolean literals <tt>false</tt> and <tt>true</tt>.

    true
    false
    null
    undefined


Note: all the predefined literals are case-insensitive.

<a name="1AqlLiteralsNumber"></a>

#### Numeric literals

Numeric literals can be integers or real values. They can optionally be signed using the <tt>+</tt> or <tt>-</tt> symbols. The scientific notation is also supported.

    1
    42
    -1
    -42
    
    1.23
    -99.99
    0.1
    -4.87e103


All numeric values are treated as 64-bit double-precision values internally. The format used is IEEE 754.

<a name="1AqlLiteralsString"></a>

#### String literals

String literals are enclosed in single or double quotes. The quote character within the string literal must be escaped using the <tt>\\</tt> symbol. Backslash literals must also be escaped using the <tt>\\</tt> symbol.

    "yikes!"
    "don\'t know"
    "this is a longer string."
    "the path separator on Windows is \\\\"
    
    \'yikes!\'
    \'don\\\'t know\'
    \'this is a longer string."
    \'the path separator on Windows is \\\\\'


The string encoding is always UTF-8. It is currently not possible to use arbitrary binary data if it is not UTF-8 encoded. A workaround to use binary data is to encode the data using base64 or other algorithms on the application side before storing, and decoding it on application side after retrieval.

<a name="1AqlCompound"></a>

### Compound types

AQL supports two compound types:<ul><li>documents: a composition of named values, each accessible by name</li><li>lists: a composition of unnamed values, each accessible by position</li></ul>


<a name="1AqlCompoundDoc"></a>

#### Documents

Documents are a composition of zero to many name/value pairs. Document attributes can individually accessed by their names.

In its easiest form, a document can be expressed as a reference to the current document of a collection that is used in the query. In this case the collection alias can be used. The document then contains all attributes and attribute values that the referenced document from the collection has.

The alternative is to construct a document on-the-fly using a <tt>document-declaration</tt>. A <tt>document-declaration</tt> starts with the <tt>{</tt> symbol and ends with the <tt>}</tt> symbol.

A <tt>document-declaration</tt> contains zero or many <tt>attribute-declaration</tt>s, seperated from each other with the <tt>,</tt> symbol. In the simplest case, a document is empty. Its declaration would then be:

    { }


Each <tt>attribute-declaration</tt> is a name/value pair. Name and value are separated using the <tt>:</tt> symbol.

The syntax for a single <tt>attribute-declaration</tt> is thus:

    attribute-name : attribute-value


The <tt>attribute-name</tt> is an unquoted string. It is not possible to use a keyword as an <tt>attribute-name</tt>.

The <tt>attribute-value</tt> can either be a <tt>collection-alias</tt> or an <tt>expression</tt>. <tt>expression</tt>s can be constructed using literals, names, (nested) documents, lists, and operators.

    { name : "Fox" }
    { name : "Fox", age : 15 }
    { name : "Fox", age : 15, is15: true, likes: { name : "Bird", type : "Robin" } }


<a name="1AqlCompoundList"></a>

#### Lists

The other supported compound type is the list type. Lists are effectively lists of (unnamed) values. Individual list elements can be accessed by their position.

An <tt>list-declaration</tt> starts with the <tt>[</tt> symbol and ends with the <tt>]</tt> symbol. A <tt>list-declaration</tt> contains zero or many <tt>expression</tt>s, seperated from each other with the <tt>,</tt> symbol.

In the easiest case, a list is empty and thus looks like:

    [ ]


List elements can be any legal <tt>expression</tt> values. Nesting of lists is supported.

    [ 1, 2, 3 ]
    [ -99, "yikes!", [ true, [ "no"], [ ] ], 1 ]
    [ { "name" : "fox" }, { "name" : "marshal" } ] 


<a name="1AqlOperators"></a>

### Operators

AQL supports a number of operators that can be used in expressions. There are comparison, logical, arithmetic, and string concatenation operators.

<a name="1AqlOperatorsComp"></a>

#### Comparison operators

The following comparison operators are supported:

<ul><li><tt>==</tt> equality</li><li><tt>!=</tt> inequality</li><li><tt><</tt> less</li><li><tt><=</tt> less or equal</li><li><tt>></tt> greater</li><li><tt>>=</tt> greater or equal</li><li><tt>in</tt> test if a value is contained in a list</li></ul>


    1 > 0
    true != null
    45 <= "yikes!"
    65 != "65"
    65 == 65
    1.23 < 1.32
    1.5 IN [ 2, 3, 1.5 ]


Each of the comparison operators returns a boolean value if the comparison can be evaluated and returns an exact result, or <tt>undefined</tt> if the comparison cannot be executed or would return an unknown result.

When comparing two values of different data types, there will not be any implicit type conversions. That means it is crucial to either compare values of the same data type or to use AQL's type casting functions before performing the comparison.

The result of the equality comparison <tt>==</tt> is true if the two values compared have the same data type and exactly the same value (or values). If the data types differ, false will be returned. If any of the operands is <tt>undefined</tt>, <tt>undefined</tt> will be returned.

The result of the inequality comparison <tt>!=</tt> is true if the two values compared have a different data type or have a different value. If one of the operands is <tt>undefined</tt>, <tt>undefined</tt> will be returned.

For the <tt><</tt>, <tt><=</tt>, <tt>></tt>, and <tt>>=</tt> comparisons, the following relative order of data types is used:<ul><li><tt>undefined</tt></li><li><tt>null</tt></li><li><tt>false</tt></li><li><tt>true</tt></li><li>numeric values,</li><li>string values</li><li>lists</li><li>documents</li></ul>


The compared operands are first compared by data type, and only by value if the two operands have the same data type.

For example, the boolean <tt>true</tt> value will always be less than any numeric or string value, any list (even an empty list) or any document. Additionally, any string value (even an empty string) will always be greater than any numeric value, a boolean value, <tt>true</tt>, or <tt>false</tt>. Comparing with <tt>undefined</tt> will result in a value of <tt>undefined</tt>

    null < false
    null < true
    null < 0
    null < ''
    null < ' '
    null < '0'
    null < 'abc'
    null < [ ]
    null < { }
    
    false < true
    false < 0
    false < ''
    false < ' '
    false < '0'
    false < 'abc'
    false < [ ]
    false < { }
    
    true < 0
    true < ''
    true < ' '
    true < '0'
    true < 'abc'
    true < [ ]
    true < { }
    
    0 < ''
    0 < ' '
    0 < '0'
    0 < 'abc'
    0 < [ ]
    0 < { }
    
    '' < ' '
    '' < '0'
    '' < 'abc'
    '' < [ ]
    '' < { }
    
    [ ] < { }


Two list values are compared by comparing their individual elements position by position. If a list element itself is a list or a document, then the element's sub elements are compared recursively.

    [ ] < [ 0 ]
    [ 1 ] < [ 2 ]
    [ 1, 2 ] < [ 2 ]
    [ 99, 99 ] < [ 100 ]
    [ false ] < [ true ]
    [ false, 1 ] < [ false, '' ]


Documents are compared by comparing their key names and their values. The key names are checked first. If one of the document operands does not have a key that the other operand has, it is considered to be less than the other document. That means the order in which keys are declared in a document is not relevant for ordering. Instead, the key names will always be sorted for the comparison.

    { } < { 'a' : 1 }
    { } < { 'a' : null }
    { 'a' : 1 } < { 'a' : 2 }
    { 'b' : 1 } < { 'a' : 0 }
    { 'a' : { 'c' : true } } < { 'a' : { 'c' : 0 } }
    { 'a' : { 'c' : true, 'a' : 0 } } < { 'a' : { 'c' : false, 'a' : 1 } }
    
    { 'a' : 1, 'b' : 2 } == { 'b' : 2, 'a' : 1 }


The <tt>in</tt> operator checks whether the left-hand operand is contained in the right-hand operand. Therefore, the right-hand operand is supposed to be a list. If the right-hand operand is not of type list, the result will be <tt>undefined</tt>. The result will also be <tt>undefined</tt> if the left-hand operand is of type <tt>undefined</tt>. If the right-hand operand is a list, the list values will be checked one by one and be compared to the left-hand operand. If the left-hand operand is equal to one of the list elements, the result will be <tt>true</tt>. Otherwise, the result will be <tt>false</tt>.

<a name="1AqlOperatorsLog"></a>

#### Logical operators

The following logical operators are supported:

<ul><li><tt>&&</tt> logical <tt>and</tt> operator</li><li><tt>||</tt> logical <tt>or</tt> operator</li><li><tt>!</tt> logical <tt>not</tt> operator</li></ul>


    1 && 0
    true || false
    !u.isInvalid
    u.age in [0, 1, 2]


The <tt>&&</tt> and <tt>||</tt> operators expect their input operands to be boolean values. They will return <tt>undefined</tt> if any of the input operands is not a boolean value. If both input operands are booleans, the result of the operation will also be a boolean.

Both <tt>&&</tt> and <tt>||</tt> use short-circuit evaluation and only evaluate the second operand if the result of the operation cannot be determined by the first operand alone.

The <tt>!</tt> operator returns boolean value if the operation input operand is a boolean value, and <tt>undefined</tt> if the input operand is not of type boolean.

<a name="1AqlOperatorsArit"></a>

#### Arithmetic operators

The following arithmetic operators are supported:

<ul><li><tt>+</tt> addition</li><li><tt>-</tt> subtraction</li><li><tt>*</tt> multiplication</li><li><tt>/</tt> division</li><li><tt>%</tt> modulus</li></ul>


These operators work with numeric values only. Invoking any of the operators with non-numeric operands will result in a value of <tt>undefined</tt>. If both operands are numeric, the result will also be a numeric value, but <tt>undefined</tt> if the result value is <tt>undefined</tt> (e.g. for division by zero) or out of range.

The unary plus and unary minus are supported as well.

    1 + 1
    33 - 99
    12.4 * 4.5
    13.0 / 0.1
    23 % 7
    -15
    +9.99


<a name="1AQLOperatorsTernary"></a>

#### Ternary operator

AQL also supports the ternary operator <tt>? :</tt> that can be used for conditional evaluation. The syntax is:

    condition-expression ? true-expression : false-expression


If <tt>condition-expression</tt> evaluates to true, the result of the ternary operator is the <tt>true-expression</tt>, otherwise, the result is the <tt>false-expression</tt>. If the condition result is <tt>undefined</tt>, the result of the ternary operator is also <tt>undefined</tt>

<a name="1AQLOperatorsOther"></a>

#### String concatenation

String concatenation can be achieved by using the <tt>concat</tt> function.

    concat('a', 'b')
    concat('Mr ', concat('Foxx', concat(' goes', ' fishing')))


<a name="1AQLOperatorsPrec"></a>

#### Operator precedence

The operator precedence is as follows (lowest precedence first):

<ul><li><tt>? :</tt> ternary operator</li><li><tt>||</tt> logical or</li><li><tt>&&</tt> logical and</li><li><tt>==</tt>, <tt>!=</tt> equality and inequality</li><li><tt>IN</tt> in operator</li><li><tt><</tt>, <tt><=</tt>, <tt>>=</tt>, <tt>></tt> less than, less than or equal, greater than or equal, greater than</li><li><tt>+</tt>, <tt>-</tt> addition, subtraction</li><li><tt>*</tt>, <tt>/</tt>, <tt>%</tt> multiplication, division, modulus</li><li><tt>!</tt> logical not</li><li><tt>-</tt>, <tt>+</tt> unary minus, unary plus</li><li><tt>.</tt> member access</li></ul>


Parentheses (<tt>(</tt> and <tt>)</tt>) can be used to enforce a different evaluation order.

<a name="1AqlSelect"></a>

## Select queries

Select queries can be used to extract data from one or many collections. The result can be restricted to certain documents, and the result can also be a modified version of the original documents.

An AQL select query has the following structure:

    SELECT select-expression 
    FROM from-expression 
    [ WHERE where-expression ]
    [ ORDER BY order-by-expression ]
    [ LIMIT limit-expression ]


Note: the terms <tt>SELECT</tt>, <tt>FROM</tt>, <tt>WHERE</tt>, <tt>ORDER</tt>, <tt>BY</tt>, and <tt>LIMIT</tt> are keywords.

The select part of a query, consisting of the <tt>SELECT</tt> keyword plus the <tt>select-expression</tt> is mandatory, so is the from part, consisting of the <tt>FROM</tt> keyword plus the <tt>join-expression</tt>.

The where, order by and limit parts are optional.

<a name="1AqlSelectClause"></a>

### Select clause

The <tt>select-expression</tt> determines the structure of the documents to be returned by the select. There are two ways to define the structure of the documents to return. Therefore, the <tt>select-expression</tt> can either be <tt>collection-alias</tt> or a newly constructed document.

To select all documents from a collection without alteration use the following syntax:

    SELECT collection-alias 
    FROM collection-name collection-alias


Example (assumes there is a collection named <tt>users</tt>):

    SELECT u
    FROM users u


You can also construct new documents using expressions that may or may not contain attributes of the documents found:

    SELECT { } 
    FROM users u
    
    SELECT { name: "yikes!" }
    FROM users u
    
    SELECT { age: 15, likes: [ "fishing", "swimming"] }
    FROM users u
    
    SELECT { name: u.name, age: u.age } 
    FROM users u
    
    SELECT { name: u.name, nextAge : u.age + 1 } 
    FROM users u
    
    SELECT { person: { name: u.name, age: u.u_age }, likes: [ "fishing", "swimming"] } 
    FROM users u


Note: document attributes always need to be accessed in combination with their <tt>collection-alias</tt>. Furthermore if a document attribute is used and it is not defined in the current document, the attribute will be assigned a value of <tt>null</tt>.

<a name="1AqlFrom"></a>

## From clause

An AQL select query must have a from clause. The from clause defines the collections that should be accessed by the query. The from clause always starts with the <tt>FROM</tt> keyword, following by a list of collections.

Each collection must be declared using a <tt>collection-definition</tt>. It looks like:

    collection-name collection-alias


Where <tt>collection-name</tt> is the name of the collection and <tt>collection-alias</tt> is its alias.

Specifying an alias is mandatory. Aliases must be unique within the context of one query, i.e. the same alias cannot be used multiple times in the same query.

The <tt>from-expression</tt> of a query can either consist of a single <tt>collection-definition</tt> or multiple joined <tt>collection-definition</tt>s.

<a name="1AqlFromSingle"></a>

### Single collection access

As we've seen before, the <tt>collection-definition</tt> for a single collection can look as follows:

    users u


In this case, the collection accessed is named <tt>users</tt> and <tt>u</tt> is used as its alias.

<a name="1AqlJoin"></a>

### Multi collection access (joins)

Data from multiple collections can be accessed together in one query, provided the documents from the collections satisfy some criteria. This is called joining. There are 3 different types of joins, but all have the same structure:

    left-collection join-type right-collection on-expression


<tt>left-collection</tt> and <tt>right-collection</tt> are simply <tt>collection-definition</tt>s. <tt>join-type</tt> is one of<ul><li><tt>INNER JOIN</tt></li><li><tt>LEFT JOIN</tt></li><li><tt>RIGHT JOIN</tt></li><li><tt>LIST JOIN</tt></li></ul>


The <tt>on-expression</tt> consists of the <tt>ON</tt> keyword, followed by a <tt>(</tt> and an expression and is terminated by a <tt>)</tt> symbol.

The <tt>left-collection</tt> and <tt>right-collection</tt> values define which collections should be joined to together, the <tt>join-types</tt> determines how to join, and the <tt>on-expression</tt> determines what match criteria should be applied.

Multiple joins are evaluated from left to right. That means <tt>on-expression</tt>s can only contain references to collections that have been specified before (left) of them. References to collections specified on the right of them will cause a parse error.

<a name="1AllInnerJoin"></a>

#### Inner join

An inner join outputs the documents from both the left and right hand sides of the join if, and only if the <tt>on-condition</tt> is true.

    SELECT u
    FROM users u
    INNER JOIN locations locs ON (u.id == locs.uid)


There will be one result document for each match found. As each document on the left side might match multiple documents on the right side (and vice versa), this means that each document from either side might appear multiple times in the result.

<a name="1AllOuterJoin"></a>

#### Left and right (outer) joins

A left (outer) join outputs the documents from both the left and right hand sides of the join if, and only if the <tt>on-condition</tt> is true.

Additionally, it will output the document on the left hand side of the join if no matching document on the right side can be found. If this is the case, the right document will be substituted with <tt>null</tt> when the result is produced.

    SELECT { name : u.name, latitude : locs.latitude ? locs.latitude : null, longitude : locs.longitude ? locs.longitude : null }
    FROM users u
    LEFT JOIN locations locs ON (u.id == locs.uid)
    
    SELECT { name : u.name, latitude : locs.latitude ? locs.latitude : null, longitude : locs.longitude ? locs.longitude : null }
    FROM locations locs
    RIGHT JOIN users u ON (u.id == locs.uid)


There will be one result document for each match found.

As each document on the left side might match multiple documents on the right side (and vice versa), this means that each document from either side might appear multiple times in the result. If a document on the left side has no matching document on the right side, it will be output exactly once. Altogether this means all documents from the left hand side will be contained in the result set at least once.

A right (outer) join acts like a left (outer join) but the roles of the left and right operands are swapped. Thus, right joins are implemented as reversed left joins (i.e. left joins with their operands swapped).

<a name="1AllInnerJoin"></a>

#### Inner join

A list join outputs all documents on the left hand side exactly once, and for each document, it produces a list of matching documents of the right hand side. The list is produced as a list of complete documents of the right hand side.

    SELECT { name : u.name, latitude : locs.latitude ? locs.latitude : null, longitude : locs.longitude ? locs.longitude : null }
    FROM users u
    LEFT JOIN locations locs ON (u.id == locs.uid)
    
    SELECT { name : u.name, latitude : locs.latitude ? locs.latitude : null, longitude : locs.longitude ? locs.longitude : null }
    FROM locations locs
    RIGHT JOIN users u ON (u.id == locs.uid)


<a name="1GeoQueries"></a>

### Geo restrictions

AQL supports special geo restrictions in case a collection has a geo index defined for it. These queries can be used to find document that have coordinates attached to them that are located around some two-dimensional geo point (reference point).

There are two types of geo queries:<ul><li>WITHIN: finds all documents that have coordinates that are within a certain radius around the reference point</li><li>NEAR: finds the first n documents whose coordinates have the least distance to the reference point</li></ul>


For all geo queries, the distance between the coordinates as specified in the document and the reference point. This distance is returned as an additional (virtual) collection. This collection can be used in other parts of the query (e.g. WHERE condition) by using its alias.

Geo queries extend the FROM/JOIN syntax as follows:

    FROM collection-name collection-alias
    WITHIN geo-alias = ( document-coordinate, reference-coordinate, radius )
    
    FROM collection-name collection-alias
    NEAR geo-alias = ( document-coordinate, reference-coordinate, number-of-documents )


For the <tt>geo-alias</tt>, the same naming rules apply as for normal collections. It must be unique within the query. The <tt>document-coordinate</tt> can either be a list of two attribute names, or two separate attribute names, separated by a comma. The attribute names in <tt>document-coordinate</tt> must refer to the <tt>collection-alias</tt> specified directly before the geo query. The first attribute is interpreted as the latitude attribute name, the second as the longitude attribute name.

The reference coordinate can either be a list of two numbers, or or two separate numbers, separated by a comma. The first number is interpreted as the latitude value, the second number as the longitude value of the reference point.

    FROM users u
    WITHIN d = ( [ users.x, users.y ], [ 10.3, 40.5 ], 10000 )
    
    FROM users u
    WITHIN d = ( users.x, users.y , 10.3, 40.5 , 10000 )
    
    FROM users u
    WITHIN d = ( [ users.x, users.y ], [ 10.3, 40.5 ], 25 )
    
    FROM users u
    WITHIN d = ( users.x, users.y, 10.3, 40.5, 25 )


For WITHIN, the <tt>radius</tt> is specified in meters. For NEAR, the <tt>number-of-documents</tt> value will restrict the result to at most this number of documents.

Geo restrictions can be used for joined collections as well. In this case, the restriction is applied first to find the relevant documents from the collection, and afterwards, the ON condition specified for the join is evaluated. Evaluating the ON condition might further reduce the result.

<a name="1AqlWhere"></a>

## Where clause

The where clause can be specified to restrict the result to documents that match certain criteria.

The where clause is initiated by the <tt>WHERE</tt> keyword, followed by an expression that defines the search condition. A document is included in the result if the search condition evaluates to <tt>true</tt>.

Geo restrictions cannot be used in the where clause.

<a name="1AqlParameter"></a>

## Parameters

AQL supports usage of query parameters, thus allowing to separate the query from the actual parameter values used. It is good practice to separate the query from the values because this will prevent the (malicious) injection of keywords and other collection names into an existing query. This injection would be dangerous because it might change the meaning of an existing query.

Using parameters, the meaning of an existing query cannot be changed. Parameters can be used everywhere in a query where literals or attributes can be used.

Two types of parameters are supported:<ul><li><tt>@0</tt> - positional parameter, starting with 0</li><li><tt>@name@</tt> - named parameter </li></ul>



