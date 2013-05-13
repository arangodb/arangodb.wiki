# ArangoDB's Query Language (AQL)

 <a href="SimpleQueries">prev</a> | <a href="UserManual">home</a> | <a href="ExtendingAql">next</a> 
<ul><li><a href="Aql">ArangoDB's Query Language (AQL)</a>
<ul><li><a href="Aql#wiki-1AqlPurpose">Introduction </a></li>
<li><a href="Aql#wiki-1AqlHowToUse">How to invoke AQL </a></li>
<li><a href="Aql#wiki-1AqlQueryResults">Query results </a></li>
<li><a href="Aql#wiki-1AqlBasics">Language basics </a>
<ul><li><a href="Aql#wiki-1AqlWhitespace">Whitespace </a></li>
<li><a href="Aql#wiki-1AqlComments">Comments </a></li>
<li><a href="Aql#wiki-1AqlKeywords">Keywords </a></li>
<li><a href="Aql#wiki-1AqlNames">Names </a></li>
<li><a href="Aql#wiki-1AqlTypes">Data types </a></li>
<li><a href="Aql#wiki-1AqlParameter">Bind parameters </a></li>
<li><a href="Aql#wiki-1AqlTypeOrder">Type and value order </a></li>
<li><a href="Aql#wiki-1AqlData">Accessing data from collections </a></li>
<li><a href="Aql#wiki-1AqlOperators">Operators </a></li>
<li><a href="Aql#wiki-1AqlFunctions">Functions </a></li>
</ul>
</li>
<li><a href="Aql#wiki-1AqlOperations">High-level operations </a>
<ul><li><a href="Aql#wiki-1AqlOperationFor">FOR </a></li>
<li><a href="Aql#wiki-1AqlOperationReturn">RETURN </a></li>
<li><a href="Aql#wiki-1AqlOperationFilter">FILTER </a></li>
<li><a href="Aql#wiki-1AqlOperationSort">SORT </a></li>
<li><a href="Aql#wiki-1AqlOperationLimit">LIMIT </a></li>
<li><a href="Aql#wiki-1AqlOperationLet">LET </a></li>
<li><a href="Aql#wiki-1AqlOperationCollect">COLLECT </a></li>
</ul>
</li>
<li><a href="Aql#wiki-1AqlAdvanced">Advanced features </a>
<ul><li><a href="Aql#wiki-1AqlSubqueries">Subqueries </a></li>
<li><a href="Aql#wiki-1AqlExpansion">Variable expansion </a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1AqlPurpose"></a>

## Introduction 

The ArangoDB query language (AQL) can be used to retrieve data that is stored in ArangoDB. The general workflow when executing a query is as follows:


<ul><li>a client application ships an AQL query to the ArangoDB server. The query text contains everything ArangoDB needs to compile the result set.</li>
<li>ArangoDB will parse the query, execute it and compile the results. If the query is invalid or cannot be executed, the server will return an error that the client can process and react to. If the query can be executed successfully, the server will return the query results to the client</li>
</ul>


AQL is mainly a declarative language, meaning that in a query it is expressed what result should be achieved and not how. AQL aims to be human- readable and therefore uses keywords from the English language. Another design goal of AQL was client independency, meaning that the language and syntax are the same for all clients, no matter what programming language the clients might use. Further design goals of AQL were to support complex query patterns, and to support the different data models ArangoDB offers.

In its purpose, AQL is similar to the Structured Query Language (SQL), but the two languages have major syntactic differences. Furthermore, to avoid any confusion between the two languages, the keywords in AQL have been chosen to be different from the keywords used in SQL.

AQL currently supports reading data only. That means you can use the language to issue read-requests on your database, but modifying data via AQL is currently not supported.

For some example queries, please refer to the page <a href="AqlExamples">AQL Examples</a>.

<a name="1AqlHowToUse"></a>

## How to invoke AQL 

You can run AQL queries from your application via the HTTP REST API. The full API description is available at <a href="HttpCursor">HTTP Interface for AQL Query Cursors</a>.

You can also run AQL queries from arangosh. To do so, first create an ArangoStatement object as follows: 

    arangosh> stmt = db._createStatement( { "query": "FOR i IN [ 1, 2 ] RETURN i * 2" } );
    [object ArangoStatement]


To execute the query, use the <tt>execute</tt> method: 

    arangosh> c = stmt.execute();
    [object ArangoQueryCursor]


This has executed the query. The query results are available in a cursor now. The cursor can return all its results at once using the <tt>elements</tt> method: 

    arangosh> c.elements();
    [2, 4]


To execute a query using bind parameters, you need to create a statement first and then bind the parameters to it before execution: 

    arangosh> stmt = db._createStatement( { "query": "FOR i IN [ @one, @two ] RETURN i * 2" } );
    [object ArangoStatement]
    arangosh> stmt.bind("one", 1);
    arangosh> stmt.bind("two", 2);
    arangosh> c = stmt.execute();
    [object ArangoQueryCursor]


The cursor results can then be dumped or traversed: 

    arangosh> while (c.hasNext()) { print(c.next()); }
    2
    4


Please note that each cursor can be used exactly once as they are forward-only. Once all cursor results have been dumped or iterated, the cursor is empty. To iterate through the results again, the query needs to be re-executed.

<a name="1AqlQueryResults"></a>

## Query results 

<a name="1AqlQueryResultsSet"></a>

### Result sets 

The result of an AQL query is a list of values. The individual values in the result list may or may not have a homogenuous structure, depending on what is actually queried.

For example, when returning data from a collection with inhomogenuous documents (the individual documents in the collection have different attribute names) without modification, the result values will as well have an inhomogenuous structure. Each result value itself is a document: 

    FOR u IN users
      RETURN u
    
    [ { "id" : 1, "name" : "John", "active" : false }, 
      { "age" : 32, "id" : 2, "name" : "Vanessa" }, 
      { "friends" : [ "John", "Vanessa" ], "id" : 3, "name" : "Amy" } ]


However, if a fixed set of attributes from the collection is queried, then the query result values will have a homogenuous structure. Each result value is still a document: 

    FOR u IN users
      RETURN { "id" : u.id, "name" : u.name }
    
    [ { "id" : 1, "name" : "John" }, 
      { "id" : 2, "name" : "Vanessa" }, 
      { "id" : 3, "name" : "Amy" } ]


It is also possible to query just scalar values. In this case, the result set is a list of scalars, and each result value is a scalar value: 

    FOR u IN users
      RETURN u.id
    
    [ 1, 2, 3 ]


If a query does not produce any results because no matching data can be found, it will produce an empty result list: 

    [ ]


<a name="1AqlQueryResultsErrors"></a>

### Errors 

Issuing an invalid query to the server will result in a parse error if the query is syntactically invalid. ArangoDB will detect such errors during query inspection and abort further processing. Instead, the error number and an error message are returned so that the errors can be fixed.

If a query passes the parsing stage, all collections referenced in the query will be opened. If any of the referenced collections is not present, query execution will again be aborted and an appropriate error message will be returned.

Executing a query might also produce run-time errors under some circumstances that cannot be predicted from inspecting the query text alone. This is because queries might use data from collections that might also be inhomogenuous. Some examples that will cause run-time errors are:


<ul><li>division by zero: will be triggered when an attempt is made to use the value <tt>0</tt> as the divisor in an arithmetic division or modulus operation</li>
<li>invalid operands for arithmetic operations: will be triggered when an attempt is made to use any non-numeric values as operands in arithmetic operations. This includes unary (unary minus, unary plus) and binary operations (plus, minus, multiplication, division, and modulus)</li>
<li>invalid operands for logical operations: will be triggered when an attempt is made to use any non-boolean values as operand(s) in logical operations. This includes unary (logical not/negation), binary (logical and, logical or), and the ternary operators.</li>
</ul>


Please refer to the <a href="ArangoErrors">Error codes and meanings</a> page for a list of error codes and meanings.

<a name="1AqlBasics"></a>

## Language basics 

<a name="1AqlWhitespace"></a>

### Whitespace 

Whitespace can be used in the query text to increase its readability. However, for the parser any whitespace (spaces, carriage returns, line feeds, and tab stops) does not have any special meaning except that it separates individual tokens in the query. Whitespace within strings or names must be enclosed in quotes in order to be preserved.

<a name="1AqlComments"></a>

### Comments 

Comments can be embedded at any position in a query. The text contained in the comment is ignored by the language parser. Comments cannot be nested, meaning the comment text may not contain another comment.

<pre>/* this is a comment */ RETURN 1
    
/* these */ RETURN /* are */ 1 /* multiple */ + /* comments */ 1
</pre>

<a name="1AqlKeywords"></a>

### Keywords 

On the top level, AQL offers the following operations:
<ul><li>FOR: list iteration</li>
<li>RETURN: results projection</li>
<li>FILTER: results filtering</li>
<li>SORT: result sorting</li>
<li>LIMIT: result slicing</li>
<li>LET: variable assignment</li>
<li>COLLECT: result grouping</li>
</ul>


Each of the above operations can be initiated in a query by using a keyword of the same name. An AQL query can (and typically does) consist of multiple of the above operations.

An example AQL query might look like this: 

    FOR u IN users
      FILTER u.type == "newbie" && u.active == true
      RETURN u.name


In this example query, the terms <tt>FOR</tt>, <tt>FILTER</tt>, and <tt>RETURN</tt> initiate the higher-level operation according to their name. These terms are also keywords, meaning that they have a special meaning in the language.

For example, the query parser will use the keywords to find out which high-level operations to execute. That also means keywords can only be used at certains locations in a query. This also makes all keywords reserved words that must not be used for other purposes than they are intended for.

For example, it is not possible to use a keyword as a collection or attribute name. If a collection or attribute need to have the same name as a keyword, the collection or attribute name needs to be quoted.

Keywords are case-insensitive, meaning they can be specified in lower, upper, or mixed case in queries. In this documentation, all keywords are written in upper case to make them distinguishable from other query parts.

In addition to the higher-level operations keywords, there are other keywords. The current list of keywords is:


<ul><li>FOR</li>
<li>RETURN</li>
<li>FILTER</li>
<li>SORT</li>
<li>LIMIT</li>
<li>LET</li>
<li>COLLECT</li>
<li>ASC</li>
<li>DESC</li>
<li>IN</li>
<li>INTO</li>
<li>NULL</li>
<li>TRUE</li>
<li>FALSE</li>
</ul>


Additional keywords might be added in future versions of ArangoDB.

<a name="1AqlNames"></a>

### Names 

In general, names are used to identify objects (collections, attributes, variables, and functions) in AQL queries.

The maximum supported length of any name is 64 bytes. Names in AQL are always case-sensitive.

Keywords must not be used as names. If a reserved keyword should be used as a name, the name must be enclosed in backticks. Enclosing a name in backticks allows using otherwise-reserved keywords as names. An example for this is: 

    FOR f IN `filter` 
      RETURN f.`sort`


Due to the backticks, <tt>filter</tt> and <tt>sort</tt> are interpreted as names and not as keywords here.

<a name="1AqlCollectionNames"></a>

#### Collection names

Collection names can be used in queries as they are. If a collection happens to have the same name as a keyword, the name must be enclosed in backticks.

Please refer to the <a href="NamingConventions">Naming Conventions in ArangoDB</a> about collection name naming conventions.

<a name="1AqlAttributeNames"></a>

#### Attribute names

When referring to attributes of documents from a collection, the fully qualified attribute name must be used. This is because multiple collections with ambiguous attribute names might be used in a query. To avoid any ambiguity, it is not allowed to refer to an unqualified attribute name.

Please refer to the <a href="NamingConventions">Naming Conventions in ArangoDB</a> for more information about the attribute naming conventions. 

    FOR u IN users
      FOR f IN friends
        FILTER u.active == true && f.active == true && u.id == f.userId
        RETURN u.name


In the above example, the attribute names <tt>active</tt>, <tt>name</tt>, <tt>id</tt>, and <tt>userId</tt> are qualified using the collection names they belong to (<tt>u</tt> and <tt>f</tt> respectively).

<a name="1AqlVariableNames"></a>

#### Variable names

AQL offers the user to assign values to additional variables in a query. All variables that are assigned a value must have a name that is unique within the context of the query. Variable names must be different from the names of any collection name used in the same query. 

    FOR u IN users
      LET friends = u.friends
      RETURN { "name" : u.name, "friends" : friends }


In the above query, <tt>users</tt> is a collection name, and both <tt>u</tt> and <tt>friends</tt> are variable names. This is because the <tt>FOR</tt> and <tt>LET</tt> operations need target variables to store their intermediate results.

Allowed characters in variable names are the letters <tt>a</tt> to <tt>z</tt> (both in lower and upper case), the numbers <tt>0</tt> to <tt>9</tt> and the underscore (<tt>_</tt>) symbol. A variable name must not start with a number. If a variable name starts with the underscore character, it must also contain at least one letter (a-z or A-Z).

<a name="1AqlTypes"></a>

### Data types 

AQL supports both primitive and compound data types. The following types are available:


<ul><li>primitive types: consisting of exactly one value
<ul><li>null: an empty value, also: the absence of a value</li>
<li>bool: boolean truth value with possible values <tt>false</tt> and <tt>true</tt></li>
<li>number: signed (real) number</li>
<li>string: UTF-8 encoded text value</li>
</ul>
</li>
<li>compound types: consisting of multiple values
<ul><li>list: sequence of values, referred to by their positions</li>
<li>document: sequence of values, referred to by their names</li>
</ul>
</li>
</ul>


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


All numeric values are treated as 64-bit double-precision values internally. The internal format used is IEEE 754.

<a name="1AqlLiteralsString"></a>

#### String literals

String literals must be enclosed in single or double quotes. If the used quote character is to be used itself within the string literal, it must be escaped using the backslash symbol. Backslash literals themselves also be escaped using a backslash. 

    "yikes!"
    "don't know"
    "this is a \"quoted\" word"
    "this is a longer string."
    "the path separator on Windows is \\"
    
    'yikes!'
    'don\'t know'
    'this is a longer string."
    'the path separator on Windows is \\'


All string literals must be UTF-8 encoded. It is currently not possible to use arbitrary binary data if it is not UTF-8 encoded. A workaround to use binary data is to encode the data using base64 or other algorithms on the application side before storing, and decoding it on application side after retrieval.

<a name="1AqlCompoundLists"></a>

#### Lists

AQL supports two compound types:


<ul><li>lists: a composition of unnamed values, each accessible by their positions</li>
<li>documents: a composition of named values, each accessible by their names</li>
</ul>


The first supported compound type is the list type. Lists are effectively sequences of (unnamed/anonymous) values. Individual list elements can be accessed by their positions. The order of elements in a list is important.

An <tt>list-declaration</tt> starts with the <tt>[</tt> symbol and ends with the <tt>]</tt> symbol. A <tt>list-declaration</tt> contains zero or many <tt>expression</tt>s, seperated from each other with the <tt>\,</tt> symbol.

In the easiest case, a list is empty and thus looks like: 

    [ ]


List elements can be any legal <tt>expression</tt> values. Nesting of lists is supported. 

    [ 1, 2, 3 ]
    [ -99, "yikes!", [ true, [ "no"], [ ] ], 1 ]
    [ [ "fox", "marshal" ] ] 


Individual list values can later be accesses by their positions using the <tt>[]</tt> accessor. The position of the accessed element must be a numeric value. Positions start at 0. It is also possible to use negative index values to access list values starting from the end of the list. This is convenient if the length of the list is unknown and access to elements at the end of the list is required. 

    // access 1st list element (element start at index 0)
    u.friends[0]
    
    // access 3rd list element
    u.friends[2]
    
    // access last list element 
    u.friends[-1]
    
    // access second last list element 
    u.friends[-2]


<a name="1AqlCompoundDocuments"></a>

#### Documents

The other supported compound type is the document type. Documents are a composition of zero to many attributes. Each attribute is a name/value pair. Document attributes can be accessed individually by their names.

Document declarations start with the `<tt>symbol and end with the</tt>`} symbol. A document contains zero to many attribute declarations, seperated from each other with the <tt>\,</tt> symbol. In the simplest case, a document is empty. Its declaration would then be: 

    { }


Each attribute in a document is a name/value pair. Name and value of an attribute are separated using the <tt>:</tt> symbol.

The attribute name is mandatory and must be specified as a quoted or unquoted string. If a keyword is to be used as an attribute name, the name must be quoted.

Any valid expression can be used as an attribute value. That also means nested documents can be used as attribute values 

    { name : "Peter" }
    { "name" : "Vanessa", "age" : 15 }
    { "name" : "John", likes : [ "Swimming", "Skiing" ], "address" : { "street" : "Cucumber lane", "zip" : "94242" } }


Individual document attributes can later be accesses by their names using the <tt>.</tt> accessor. If a non-existing attribute is accessed, the result is <tt>null</tt>. 

    u.address.city.name
    u.friends[0].name.first


<a name="1AqlParameter"></a>

### Bind parameters 

AQL supports the usage of bind parameters, thus allowing to separate the query text from literal values used in the query. It is good practice to separate the query text from the literal values because this will prevent (malicious) injection of keywords and other collection names into an existing query. This injection would be dangerous because it might change the meaning of an existing query.

Using bind parameters, the meaning of an existing query cannot be changed. Bind parameters can be used everywhere in a query where literals can be used.

The syntax for bind parameters is <tt>\@nameparameter</tt> where <tt>nameparameter</tt> is the actual parameter name. The bind parameter values need to be passed along with the query when it is executed, but not as part of the query text itself. Please refer to the <a href="HttpCursor#wiki-1HttpCursorHttp">Accessing Cursors via HTTP </a> manual section for information about how to pass the bind parameter values to the server. 

    FOR u IN users
      FILTER u.id == @id && u.name == @nameparameter
      RETURN u


Bind parameter names must start with any of the letters <tt>a</tt> to <tt>z</tt> (both in lower and upper case) or a digit (<tt>0</tt> to <tt>9</tt>), and can be followed by any letter, digit, or the underscore symbol.

A special type of bind parameter exists for injecting collection names. This type of bind parameter has a name prefixed with an additional <tt>\@</tt> symbol (thus when using the bind parameter in a query, two <tt>\@</tt> symbols must be used. 

    FOR u IN @@collection
      FILTER u.active == true
        RETURN u


<a name="1AqlTypeOrder"></a>

### Type and value order 

When checking for equality or inequality or when determining the sort order of values, AQL uses a deterministic algorithm that takes both the data types and the actual values into account.

The compared operands are first compared by their data types, and only by their data values if the operands have the same data types.

The following type order is used when comparing data types: 

    null < bool  < number < string < list < document


This means <tt>null</tt> is the smallest type in AQL, and <tt>document</tt> is the type with the highest order. If the compared operands have a different type, then the comparison result is determined and the comparison is finished.

For example, the boolean <tt>true</tt> value will always be less than any numeric or string value, any list (even an empty list) or any document. Additionally, any string value (even an empty string) will always be greater than any numeric value, a boolean value, <tt>true</tt>, or <tt>false</tt>. 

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


If the two compared operands have the same data types, then the operands values are compared. For the primitive types (null, boolean, number, and string), the result is defined as follows:


<ul><li>null: <tt>null</tt> is equal to <tt>null</tt></li>
<li>boolean:<tt>false</tt> is less than <tt>true</tt></li>
<li>number: numeric values are ordered by their cardinal value</li>
<li>string: string values are ordered using a localized comparison, see <a href="CommandLine#wiki-1CommandLineDefaultLanguage">--default-language</a></li>
</ul>


Note: unlike in SQL, <tt>null</tt> can be compared to any value, including <tt>null</tt> itself, without the result being converted into <tt>null</tt> automatically.

For compound, types the following special rules are applied:

Two list values are compared by comparing their individual elements position by position, starting at the first element. For each position, the element types are compared first. If the types are not equal, the comparison result is determined, and the comparison is finished. If the types are equal, then the values of the two elements are compared. If one of the lists is finished and the other list still has an element at a compared position, then <tt>null</tt> will be used as the element value of the fully traversed list.

If a list element is itself a compound value (a list or a document), then the comparison algorithm will check the element's sub values recursively. element's sub elements are compared recursively. 

    [ ] < [ 0 ]
    [ 1 ] < [ 2 ]
    [ 1, 2 ] < [ 2 ]
    [ 99, 99 ] < [ 100 ]
    [ false ] < [ true ]
    [ false, 1 ] < [ false, '' ]


Two documents operands are compared by checking attribute names and value. The attribute names are compared first. Before attribute names are compared, a combined list of all attribute names from both operands is created and sorted lexicographically. This means that the order in which attributes are declared in a document is not relevant when comparing two documents.

The combined and sorted list of attribute names is then traversed, and the respective attributes from the two compared operands are then looked up. If one of the documents does not have an attribute with the sought name, its attribute value is considered to be <tt>null</tt>. Finally, the attribute value of both documents is compared using the beforementioned data type and value comparison. The comparisons are performed for all document attributes until there is an unambiguous comparison result. If an unambiguous comparison result is found, the comparison is finished. If there is no unambiguous comparison result, the two compared documents are considered equal. 

    { } < { "a" : 1 }
    { } < { "a" : null }
    { "a" : 1 } < { "a" : 2 }
    { "b" : 1 } < { "a" : 0 }
    { "a" : { "c" : true } } < { "a" : { "c" : 0 } }
    { "a" : { "c" : true, "a" : 0 } } < { "a" : { "c" : false, "a" : 1 } }
    
    { "a" : 1, "b" : 2 } == { "b" : 2, "a" : 1 }


<a name="1AqlData"></a>

### Accessing data from collections 

Collection data can be accessed by specifying a collection name in a query. A collection can be understood as a list of documents, and that is how they are treated in AQL. Documents from collections are normally accessing using the <tt>FOR</tt> keyword. Note that when iterating over documents from a collection, the order of documents is undefined. To traverse documents in an explicit and deterministic order, the <tt>SORT</tt> keyword should be used in addition.

Data in collections is stored in documents, with each document potentially having different attributes than other documents. This is true even for documents of the same collection.

It is therefore quite normal to encounter documents that do not have some or all of the attributes that are queried in an AQL query. In this case, the non-existing attributes in the document will be treated as if they would exist with a value of <tt>null</tt>. That means that comparing a document attribute to <tt>null</tt> will return true if the document has the particular attribute and the attribute has a value of <tt>null</tt>, or that the document does not have the particular attribute at all.

For example, the following query will return all documents from the collection <tt>users</tt> that have a value of <tt>null</tt> in the attribute <tt>name</tt>, plus all documents from <tt>users</tt> that do not have the <tt>name</tt> attribute at all: 

    FOR u IN users
      FILTER u.name == null
      RETURN u


Furthermore, <tt>null</tt> is less than any other value (excluding <tt>null</tt> itself). That means documents with non-existing attributes might be included in the result when comparing attribute values with the less than or less equal operators.

For example, the following query with return all documents from the collection <tt>users</tt> that have an attribute <tt>age</tt> with a value less than <tt>39</tt>, but also all documents from the collection that do not have the attribute <tt>age</tt> at all. 

    FOR u IN users
      FILTER u.age < 39
      RETURN u


This behavior should always be taken into account when writing queries.

<a name="1AqlOperators"></a>

### Operators 

AQL supports a number of operators that can be used in expressions. There are comparison, logical, arithmetic, and the ternary operator.

<a name="1AqlOperatorsComparison"></a>

#### Comparison operators

Comparison (or relational) operators compare two operands. They can be used with any input data types, and will return a boolean result value.

The following comparison operators are supported:


<ul><li><tt>==</tt> equality</li>
<li><tt>!=</tt> inequality</li>
<li><tt>&lt;</tt> less than</li>
<li><tt>&lt;=</tt> less or equal</li>
<li><tt>&gt;</tt> greater than</li>
<li><tt>&gt;=</tt> greater or equal</li>
<li><tt>in</tt> test if a value is contained in a list</li>
</ul>


The <tt>in</tt> operator expects the second operand to be of type list. All other operators accept any data types for the first and second operands.

Each of the comparison operators returns a boolean value if the comparison can be evaluated and returns <tt>true</tt> if the comparison evaluates to true, and <tt>false</tt> otherwise.

Some examples for comparison operations in AQL: 

    1 > 0
    true != null
    45 <= "yikes!"
    65 != "65"
    65 == 65
    1.23 < 1.32
    1.5 IN [ 2, 3, 1.5 ]


<a name="1AqlOperatorsLogical"></a>

#### Logical operators

Logical operators combine two boolean operands in a logical operation and return a boolean result value.

The following logical operators are supported:


<ul><li><tt>&&</tt> logical and operator</li>
<li><tt>||</tt> logical or operator</li>
<li><tt>!</tt> logical not/negation operator</li>
</ul>


Some examples for logical operations in AQL: 

    u.age > 15 && u.address.city != ""
    true || false
    !u.isInvalid


The <tt>&&</tt>, <tt>||</tt>, and <tt>!</tt> operators expect their input operands to be boolean values each. If a non-boolean operand is used, the operation will fail with an error. In case all operands are valid, the result of each logical operator is a boolean value.

Both the <tt>&&</tt> and <tt>||</tt> operators use short-circuit evaluation and only evaluate the second operand if the result of the operation cannot be determined by checking the first operand alone.

<a name="1AqlOperatorsArithmetic"></a>

#### Arithmetic operators

Arithmetic operators perform an arithmetic operation on two numeric operands. The result of an arithmetic operation is again a numeric value. operators are supported:

AQL supports the following arithmetic operators:


<ul><li><tt>+</tt> addition</li>
<li><tt>-</tt> subtraction</li>
<li><tt>*</tt> multiplication</li>
<li><tt>/</tt> division</li>
<li><tt>%</tt> modulus</li>
</ul>


These operators work with numeric operands only. Invoking any of the operators with non-numeric operands will result in an error. An error will also be raised for some other edge cases as division by zero, numeric over- or underflow etc. If both operands are numeric and the computation result is also valid, the result will be returned as a numeric value.

The unary plus and unary minus are supported as well.

Some example arithmetic operations: 

    1 + 1
    33 - 99
    12.4 * 4.5
    13.0 / 0.1
    23 % 7
    -15
    +9.99


<a name="1AQLOperatorTernary"></a>

#### Ternary operator

AQL also supports a ternary operator that can be used for conditional evaluation. The ternary operator expects a boolean condition as its first operand, and it returns the result of the second operand if the condition evaluates to true, and the third operand otherwise.

Example: 

    u.age > 15 || u.active == true ? u.userId : null


<a name="1AQLOperatorsPrecedence"></a>

#### Operator precedence

The operator precedence in AQL is as follows (lowest precedence first):


<ul><li><tt>? :</tt> ternary operator</li>
<li><tt>||</tt> logical or</li>
<li><tt>&&</tt> logical and</li>
<li><tt>==</tt>, <tt>!=</tt> equality and inequality</li>
<li><tt>in</tt> in operator</li>
<li><tt>&lt;</tt>, <tt>&lt;=</tt>, <tt>&gt;=</tt>, <tt>&gt;</tt> less than, less equal, greater equal, greater than</li>
<li><tt>+</tt>, <tt>-</tt> addition, subtraction</li>
<li><tt>*</tt>, <tt>/</tt>, <tt>%</tt> multiplication, division, modulus</li>
<li><tt>!</tt>, <tt>+</tt>, <tt>-</tt> logical negation, unary plus, unary minus</li>
<li><tt>[*]</tt> expansion</li>
<li><tt>()</tt> function call</li>
<li><tt>.</tt> member access</li>
<li><tt>[]</tt> indexed value access</li>
</ul>


The parentheses <tt>(</tt> and <tt>)</tt> can be used to enforce a different operator evaluation order.

<a name="1AqlFunctions"></a>

### Functions 

AQL supports functions to allow more complex computations. Functions can be called at any query position where an expression is allowed. The general function call syntax is: 

    FUNCTIONNAME(arguments)


where <tt>FUNCTIONNAME</tt> is the name of the function to be called, and <tt>arguments</tt> is a comma-separated list of function arguments. If a function does not need any arguments, the argument list can be left empty. However, even if the argument list is empty the parentheses around it are still mandatory to make function calls distinguishable from variable names.

Some example function calls: 

    HAS(user, "name")
    LENGTH(friends)
    COLLECTIONS()


In contrast to collection and variable names, function names are case-insensitive, i.e. <tt>LENGTH(foo)</tt> and <tt>length(foo)</tt> are equivalent.

<a name="1AqlFunctionsExtending"></a>

#### Extending AQL

Since ArangoDB 1.3, it is possible to extend AQL with user-defined functions. These functions need to be written in Javascript, and be registered before usage in a query.

Please refer to <a href="ExtendingAql">Extending AQL with User Functions</a> for more details on this.

By default, any function used in an AQL query will be sought in the built-in function namespace <tt>_aql</tt>. This is the default namespace that contains all AQL functions that are shipped with ArangoDB. To refer to a user-defined AQL function, the function name must be fully qualified to also include the user-defined namespace. The <tt>:</tt> symbol is used as the namespace separator: 

    MYGROUP:MYFUNC()
    
    MYFUNCTIONS.MATH.RANDOM()


As all AQL function names, user function names are also case-insensitive.

<a name="1AqlFunctionsCasting"></a>

#### Type cast functions

As mentioned before, some of the operators expect their operands to have a certain data type. For example, the logical operators expect their operands to be boolean values, and the arithmetic operators expect their operands to be numeric values. If an operation is performed with operands of an unexpect type, the operation will fail with an error. To avoid such failures, value types can be converted explicitly in a query. This is called type casting.

In an AQL query, type casts are performed only upon request and not implicitly. This helps avoiding unexpected results. All type casts have to be performed by invoking a type cast function. AQL offers several type cast functions for this task. Each of the these functions takes an operand of any data type and returns a result value of type corresponding to the function name (e.g. <tt>TO_NUMBER()</tt> will return a number value):


<ul><li> <tt>TO_BOOL(<tt>value</tt>) </tt>: takes an input  <tt>value</tt> of any type and converts it into the appropriate boolean value as follows:
<ul><li><tt>null</tt> is converted to <tt>false</tt>.</li>
<li>Numbers are converted to <tt>true</tt> if they are unequal to 0, and to <tt>false</tt> otherwise.</li>
<li>Strings are converted to <tt>true</tt> if they are non-empty, and to <tt>false</tt> otherwise.</li>
<li>Lists are converted to <tt>true</tt> if they are non-empty, and to <tt>false</tt> otherwise.</li>
<li>Documents are converted to <tt>true</tt> if they are non-empty, and to <tt>false</tt> otherwise.</li>
</ul>
</li>
</ul>



<ul><li> <tt>TO_NUMBER(<tt>value</tt>) </tt>: takes an input  <tt>value</tt> of any type and converts it into a numeric value as follows:
<ul><li><tt>null</tt>, <tt>false</tt>, lists, and documents are converted to the value <tt>0</tt>.</li>
<li><tt>true</tt> is converted to <tt>1</tt>.</li>
<li>Strings are converted to their numeric equivalent if the full string content is is a valid number, and to <tt>0</tt> otherwise.</li>
</ul>
</li>
</ul>



<ul><li> <tt>TO_STRING(<tt>value</tt>) </tt>: takes an input  <tt>value</tt> of any type and converts it into a string value as follows:
<ul><li><tt>null</tt> is converted to the string <tt>"null"</tt></li>
<li><tt>false</tt> is converted to the string <tt>"false"</tt>, <tt>true</tt> to the string <tt>"true"</tt></li>
<li>numbers, lists, and documents are converted to their string equivalents.</li>
</ul>
</li>
</ul>



<ul><li> <tt>TO_LIST(<tt>value</tt>) </tt>: takes an input  <tt>value</tt> of any type and converts it into a list value as follows:
<ul><li><tt>null</tt> is converted to an empty list</li>
<li>Boolean values, numbers, and strings are converted to a list containing the original value as its single element</li>
<li>Documents are converted to a list containing their attribute values as list elements</li>
</ul>
</li>
</ul>


<a name="1AqlFunctionsChecking"></a>

#### Type check functions

AQL also offers functions to check the data type of a value at runtime. The following type check functions are available. Each of these functions takes an argument of any data type and returns true if the value has the type that is checked for, and false otherwise.

The following type check functions are available:


<ul><li> <tt>IS_NULL(<tt>value</tt>) </tt>: checks whether  <tt>value</tt> is a <tt>null</tt> value</li>
</ul>



<ul><li> <tt>IS_BOOL(<tt>value</tt>) </tt>: checks whether  <tt>value</tt> is a boolean value</li>
</ul>



<ul><li> <tt>IS_NUMBER(<tt>value</tt>) </tt>: checks whether  <tt>value</tt> is a numeric value</li>
</ul>



<ul><li> <tt>IS_STRING(<tt>value</tt>) </tt>: checks whether  <tt>value</tt> is a string value</li>
</ul>



<ul><li> <tt>IS_LIST(<tt>value</tt>) </tt>: checks whether  <tt>value</tt> is a list value</li>
</ul>



<ul><li> <tt>IS_DOCUMENT(<tt>value</tt>) </tt>: checks whether  <tt>value</tt> is a document value</li>
</ul>


<a name="1AqlFunctionsString"></a>

#### String functions

For string processing, AQL offers the following functions:


<ul><li> <tt>CONCAT(<tt>value1</tt>,  <tt>value2</tt>, ...  <tt>valuen</tt>) </tt>: concatenate the strings passed as in  <tt>value1</tt> to  <tt>valuen</tt>. <tt>null</tt> values are ignored.</li>
</ul>



<ul><li> <tt>CONCAT_SEPARATOR(<tt>separator</tt>,  <tt>value1</tt>,  <tt>value2</tt>, ...  <tt>valuen</tt>) </tt>: concatenate the strings passed as arguments  <tt>value1</tt> to  <tt>valuen</tt> using the  <tt>separator</tt> string. <tt>null</tt> values are ignored.</li>
</ul>



<ul><li> <tt>CHAR_LENGTH(<tt>value</tt>) </tt>: return the number of characters in  <tt>value</tt>. This is a synonym for  <tt>LENGTH(<tt>value</tt>) </tt>.</li>
</ul>



<ul><li> <tt>LOWER(<tt>value</tt>) </tt>: lower-case  <tt>value</tt></li>
</ul>



<ul><li> <tt>UPPER(<tt>value</tt>) </tt>: upper-case  <tt>value</tt></li>
</ul>



<ul><li> <tt>SUBSTRING(<tt>value</tt>,  <tt>offset</tt>,  <tt>length</tt>) </tt>: return a substring of  <tt>value</tt>, starting at  <tt>offset</tt> and with a maximum length of  <tt>length</tt> characters. Offsets start at position 0.</li>
</ul>



<ul><li> <tt>LEFT(<tt>value</tt>,  <tt>LENGTH</tt>) </tt>: returns the  <tt>LENGTH</tt> leftmost characters of the string  <tt>VALUE</tt>.</li>
</ul>



<ul><li> <tt>RIGHT(<tt>value</tt>,  <tt>LENGTH</tt>) </tt>: returns the  <tt>LENGTH</tt> rightmost characters of the string  <tt>VALUE</tt>.</li>
</ul>



<ul><li> <tt>TRIM(<tt>value</tt>,  <tt>type</tt>) </tt>: returns the string  <tt>VALUE</tt> with whitespace stripped from the start and/or end. The optional  <tt>type</tt> parameter specifies from which parts of the string the whitespace is stripped:
<ul><li> <tt>type</tt> 0 will strip whitespace from the start and end of the string</li>
<li> <tt>type</tt> 1 will strip whitespace from the start of the string only</li>
<li> <tt>type</tt> 2 will strip whitespace from the end of the string only</li>
</ul>
</li>
</ul>



<ul><li> <tt>REVERSE(<tt>value</tt>) </tt>: returns the reverse of the string  <tt>value</tt>.</li>
</ul>



<ul><li> <tt>CONTAINS(<tt>text</tt>,  <tt>search</tt>,  <tt>return-index</tt>) </tt>: checks whether the string  <tt>search</tt> is contained in the string  <tt>text</tt>. By default, this function returns <tt>true</tt> if  <tt>search</tt> is contained in  <tt>text</tt>, and <tt>false</tt> otherwise. By passing <tt>true</tt> as the third function parameter  <tt>return-index</tt>, the function will return the position of the first occurence of  <tt>search</tt> within  <tt>text</tt>, starting at offset 0, or <tt>\-1</tt> if  <tt>search</tt> is not contained in  <tt>text</tt>.The string matching performed by  <tt>CONTAINS</tt> is case-sensitive.</li>
</ul>



<ul><li> <tt>LIKE(<tt>text</tt>,  <tt>search</tt>,  <tt>case-insensitive</tt>) </tt>: checks whether the pattern  <tt>search</tt> is contained in the string  <tt>text</tt>, using wildcard matching. Returns <tt>true</tt> if the pattern is contained in  <tt>text</tt>, and <tt>false</tt> otherwise. The  <tt>pattern</tt> string can contain the wildcard characters <tt>%</tt> (meaning any sequence of characters) and <tt>_</tt> (any single character).The string matching performed by  <tt>LIKE</tt> is case-sensitive by default, but by passing <tt>true</tt> as the third parameter, the matching will be case-insensitive.The value for  <tt>search</tt> cannot be a variable or a document attribute. The actual value must be present at query parse time already.</li>
</ul>


<a name="1AqlFunctionsNumeric"></a>

#### Numeric functions

AQL offers some numeric functions for calculations. The following functions are supported:


<ul><li> <tt>FLOOR(<tt>value</tt>) </tt>: returns the integer closest but not greater to  <tt>value</tt></li>
</ul>



<ul><li> <tt>CEIL(<tt>value</tt>) </tt>: returns the integer closest but not less than  <tt>value</tt></li>
</ul>



<ul><li> <tt>ROUND(<tt>value</tt>) </tt>: returns the integer closest to  <tt>value</tt></li>
</ul>



<ul><li> <tt>ABS(<tt>value</tt>) </tt>: returns the absolute part of  <tt>value</tt></li>
</ul>



<ul><li> <tt>SQRT(<tt>value</tt>) </tt>: returns the square root of  <tt>value</tt></li>
</ul>



<ul><li> <tt>RAND()</tt>: returns a pseudo-random number between 0 and 1</li>
</ul>


<a name="1AqlFunctionsList"></a>

#### List functions

AQL supports the following functions to operate on list values:


<ul><li> <tt>LENGTH(<tt>list</tt>) </tt>: returns the length (number of list elements) of  <tt>list</tt>. If  <tt>list</tt> is a document, returns the number of attribute keys of the document, regardless of their values.</li>
</ul>



<ul><li> <tt>MIN(<tt>list</tt>) </tt>: returns the smallest element of  <tt>list</tt>. <tt>null</tt> values are ignored. If the list is empty or only <tt>null</tt> values are contained in the list, the function will return <tt>null</tt>.</li>
</ul>



<ul><li> <tt>MAX(<tt>list</tt>) </tt>: returns the greatest element of  <tt>list</tt>. <tt>null</tt> values are ignored. If the list is empty or only <tt>null</tt> values are contained in the list, the function will return <tt>null</tt>.</li>
</ul>



<ul><li> <tt>AVERAGE(<tt>list</tt>) </tt>: returns the average (arithmetic mean) of the values in  <tt>list</tt>. This requires the elements in  <tt>list</tt> to be numbers. <tt>null</tt> values are ignored. If the list is empty or only <tt>null</tt> values are contained in the list, the function will return <tt>null</tt>.</li>
</ul>



<ul><li> <tt>SUM(<tt>list</tt>) </tt>: returns the sum of the values in  <tt>list</tt>. This requires the elements in  <tt>list</tt> to be numbers. <tt>null</tt> values are ignored.</li>
</ul>



<ul><li> <tt>MEDIAN(<tt>list</tt>) </tt>: returns the median value of the values in  <tt>list</tt>. This requires the elements in  <tt>list</tt> to be numbers. <tt>null</tt> values are ignored. If the list is empty or only <tt>null</tt> values are contained in the list, the function will return <tt>null</tt>.</li>
</ul>



<ul><li> <tt>VARIANCE_POPULATION(<tt>list</tt>) </tt>: returns the population variance of the values in  <tt>list</tt>. This requires the elements in  <tt>list</tt> to be numbers. <tt>null</tt> values are ignored. If the list is empty or only <tt>null</tt> values are contained in the list, the function will return <tt>null</tt>.</li>
</ul>



<ul><li> <tt>VARIANCE_SAMPLE(<tt>list</tt>) </tt>: returns the sample variance of the values in  <tt>list</tt>. This requires the elements in  <tt>list</tt> to be numbers. <tt>null</tt> values are ignored. If the list is empty or only <tt>null</tt> values are contained in the list, the function will return <tt>null</tt>.</li>
</ul>



<ul><li> <tt>STDDEV_POPULATION(<tt>list</tt>) </tt>: returns the population standard deviation of the values in  <tt>list</tt>. This requires the elements in  <tt>list</tt> to be numbers. <tt>null</tt> values are ignored. If the list is empty or only <tt>null</tt> values are contained in the list, the function will return <tt>null</tt>.</li>
</ul>



<ul><li> <tt>STDDEV_SAMPLE(<tt>list</tt>) </tt>: returns the sample standard deviation of the values in  <tt>list</tt>. This requires the elements in  <tt>list</tt> to be numbers. <tt>null</tt> values are ignored. If the list is empty or only <tt>null</tt> values are contained in the list, the function will return <tt>null</tt>.</li>
</ul>



<ul><li> <tt>REVERSE(<tt>list</tt>) </tt>: returns the elements in  <tt>list</tt> in reversed order.</li>
</ul>



<ul><li> <tt>FIRST(<tt>list</tt>) </tt>: returns the first element in  <tt>list</tt> or <tt>null</tt> if the list is empty.</li>
</ul>



<ul><li> <tt>LAST(<tt>list</tt>) </tt>: returns the last element in  <tt>list</tt> or <tt>null</tt> if the list is empty.</li>
</ul>



<ul><li> <tt>UNIQUE(<tt>list</tt>) </tt>: returns all unique elements in  <tt>list</tt>. To determine uniqueness, the function will use the comparison order defined in <a href="Aql#wiki-1AqlTypeOrder">Type and value order </a>. Calling this function might return the unique elements in any order.</li>
</ul>



<ul><li> <tt>UNION(<tt>list1, list2, ...</tt>) </tt>: returns the union of all lists specified. The function expects at least two list values as its arguments. Note: no duplicates will be removed. In order to remove duplicates, please use the <tt>UNIQUE</tt> function.Example: RETURN UNION( [ 1, 2, 3 ], [ 1, 2 ] )will produce: [ [ 1, 2, 3, 1, 2 ] ]with duplicate removal:RETURN UNIQUE( UNION( [ 1, 2, 3 ], [ 1, 2 ] ) )will produce: [ [ 1, 2, 3 ] ]</li>
</ul>


Apart from these functions, AQL also offers several language constructs (e.g. <tt>FOR</tt>, <tt>SORT</tt>, <tt>LIMIT</tt>, <tt>COLLECT</tt>) to operate on lists.

<a name="1AqlFunctionsDocument"></a>

#### Document functions

AQL supports the following functions to operate on document values:


<ul><li> <tt>MATCHES(<tt>document</tt>,  <tt>examples</tt>,  <tt>return-index</tt>) </tt>: compares the document  <tt>document</tt> against each example document provided in the list  <tt>examples</tt>. If  <tt>document</tt> matches one of the examples, <tt>true</tt> is returned, and if there is no match <tt>false</tt> will be returned. The default return value type can be changed by passing <tt>true</tt> as the third function parameter  <tt>return-index</tt>. Setting this flag will return the index of the example that matched (starting at offset 0), or <tt>\-1</tt> if there was no match.The comparisons will be started with the first example. All attributes of the example will be compared against the attributes of  <tt>document</tt>. If all attributes match, the comparison stops and the result is returned. If there is a mismatch, the function will continue the comparison with the next example until there are no more examples left.The  <tt>examples</tt> must be a list of 1..n example documents, with any number of attributes each. Note: specifying an empty list of examples is not allowed.Example usage:RETURN MATCHES({ "test" : 1 }, [ { "test" : 1, "foo" : "bar" }, { "foo" : 1 }, { "test : 1 } ], true)This will return <tt>2</tt>, because the third example matches, and because the <tt>return-index</tt> flag is set to <tt>true</tt>.</li>
</ul>



<ul><li> <tt>MERGE(<tt>document1</tt>,  <tt>document2</tt>, ...  <tt>documentn</tt>) </tt>: merges the documents in  <tt>document1</tt> to  <tt>documentn</tt> into a single document. If document attribute keys are ambiguous, the merged result will contain the values of the documents contained later in the argument list.For example, two documents with distinct attribute names can easily be merged into one:RETURN MERGE( { "user1" : { "name" : "J" } }, { "user2" : { "name" : "T" } } ) [ { "user1" : { "name" : "J" }, "user2" : { "name" : "T" } } ]When merging documents with identical attribute names, the attribute values of the latter documents will be used in the end result:return MERGE( { "users" : { "name" : "J" } }, { "users" : { "name" : "T" } } ) [ { "users" : { "name" : "T" } } ]Please note that merging will only be done for top-level attributes. If you wish to merge sub-attributes, you should consider using <tt>MERGE_RECURSIVE</tt> instead.</li>
</ul>



<ul><li> <tt>MERGE_RECURSIVE(<tt>document1</tt>,  <tt>document2</tt>, ...  <tt>documentn</tt>) </tt>: recursively merges the documents in  <tt>document1</tt> to  <tt>documentn</tt> into a single document. If document attribute keys are ambiguous, the merged result will contain the values of the documents contained later in the argument list.For example, two documents with distinct attribute names can easily be merged into one:RETURN MERGE_RECURSIVE( { "user-1" : { "name" : "J", "livesIn" : { "city" : "LA" } } }, { "user-1" : { "age" : 42, "livesIn" : { "state" : "CA" } } } ) [ { "user-1" : { "name" : "J", "livesIn" : { "city" : "LA", "state" : "CA" }, "age" : 42 } } ]</li>
</ul>



<ul><li> <tt>HAS(<tt>document</tt>,  <tt>attributename</tt>) </tt>: returns <tt>true</tt> if  <tt>document</tt> has an attribute named  <tt>attributename</tt>, and <tt>false</tt> otherwise.</li>
</ul>



<ul><li> <tt>ATTRIBUTES(<tt>document</tt>,  <tt>removeInternal</tt>,  <tt>sort</tt>) </tt>: returns the attribute names of the document  <tt>document</tt> as a list. If  <tt>removeInternal</tt> is set to <tt>true</tt>, then all internal attributes (such as <tt>_id</tt>, <tt>_key</tt> etc.) are removed from the result. If  <tt>sort</tt> is set to <tt>true</tt>, then the attribute names in the result will be sorted. Otherwise they will be returned in any order.</li>
</ul>



<ul><li> <tt>UNSET(<tt>document</tt>,  <tt>attributename</tt>, ...) </tt>: removes the attributes  <tt>attributename</tt> (can be one or many) from  <tt>document</tt>. All other attributes will be preserved. Multiple attribute names can be specified by either passing multiple individual string argument names, or by passing a list of attribute names:RETURN UNSET(doc, '_id', '_key', [ 'foo', 'bar' ])</li>
</ul>



<ul><li> <tt>KEEP(<tt>document</tt>,  <tt>attributename</tt>, ...) </tt>: keeps only the attributes  <tt>attributename</tt> (can be one or many) from  <tt>document</tt>. All other attributes will be removed from the result. Multiple attribute names can be specified by either passing multiple individual string argument names, or by passing a list of attribute names:RETURN KEEP(doc, 'firstname', 'name', 'likes')</li>
</ul>


<a name="1AqlFunctionsGeo"></a>

#### Geo functions

AQL offers the following functions to filter data based on geo indexes:


<ul><li> <tt>NEAR(<tt>collection</tt>,  <tt>latitude</tt>,  <tt>longitude</tt>,  <tt>limit</tt>,  <tt>distancename</tt>) </tt>: returns at most  <tt>limit</tt> documents from collection  <tt>collection</tt> that are near  <tt>latitude</tt> and  <tt>longitude</tt>. The result contains at most  <tt>limit</tt> documents, returned in any order. If more than  <tt>limit</tt> documents qualify, it is undefined which of the qualifying documents are returned. Optionally, the distances between the specified coordinate ( <tt>latitude</tt> and  <tt>longitude</tt>) and the document coordinates can be returned as well. To make use of that, an attribute name for the distance result has to be specified in the  <tt>distancename</tt> argument. The result documents will contain the distance value in an attribute of that name.  <tt>limit</tt> is an optional parameter since ArangoDB 1.3. If it is not specified or null, a limit value of 100 will be applied.</li>
</ul>



<ul><li> <tt>WITHIN(<tt>collection</tt>,  <tt>latitude</tt>,  <tt>longitude</tt>,  <tt>radius</tt>,  <tt>distancename</tt>) </tt>: returns all documents from collection  <tt>collection</tt> that are within a radius of  <tt>radius</tt> around that specified coordinate ( <tt>latitude</tt> and  <tt>longitude</tt>). The order in which the result documents are returned is undefined. Optionally, the distance between the coordinate and the document coordinates can be returned as well. To make use of that, an attribute name for the distance result has to be specified in the  <tt>distancename</tt> argument. The result documents will contain the distance value in an attribute of that name.</li>
</ul>


Note: these functions require the collection  <tt>collection</tt> to have at least one geo index. If no geo index can be found, calling this function will fail with an error.

<a name="1AqlFunctionsFulltext"></a>

#### Fulltext functions

AQL offers the following functions to filter data based on fulltext indexes:


<ul><li> <tt>FULLTEXT(<tt>collection</tt>,  <tt>attribute</tt>,  <tt>query</tt>) </tt>: returns all documents from collection  <tt>collection</tt> for which the attribute  <tt>attribute</tt> matches the fulltext query  <tt>query</tt>.  <tt>query</tt> is a comma-separated list of sought words (or prefixes of sought words). To distinguish between prefix searches and complete-match searches, each word can optionally be prefixed with either the <tt>prefix:</tt> or <tt>complete:</tt> qualifier. Different qualifiers can be mixed in the same query. Not specifying a qualifier for a search word will implicitly execute a complete-match search for the given word:
<ul><li><tt>FULLTEXT(emails\, "body"\, "banana")</tt> will look for the word <tt>banana</tt> in the attribute <tt>body</tt> of the collection <tt>collection</tt>.</li>
</ul>

<ul><li><tt>FULLTEXT(emails\, "body"\, "banana\\,orange")</tt> will look for boths the words <tt>banana</tt> and <tt>orange</tt> in the mentioned attribute. Only those documents will be returned that contain both words.</li>
</ul>

<ul><li><tt>FULLTEXT(emails\, "body"\, "prefix:head")</tt> will look for documents that contain any words starting with the prefix <tt>head</tt>.</li>
</ul>

<ul><li><tt>FULLTEXT(emails\, "body"\, "prefix:head,complete:aspirin")</tt> will look for all documents that contain a word starting with the prefix <tt>head</tt> and that also contain the (complete) word <tt>aspirin</tt>. Note: specifying <tt>complete</tt> is optional here.</li>
</ul>

<ul><li><tt>FULLTEXT(emails\, "body"\, "prefix:cent,prefix:subst")</tt> will look for all documents that contain a word starting with the prefix <tt>cent</tt> and that also contain a word starting with the prefix <tt>subst</tt>.</li>
</ul>
If multiple search words (or prefixes) are given, then by default the results will be AND-combined, meaning only the logical intersection of all searches will be returned. It is also possible to combine partial results with a logical OR, and with a logical NOT:
<ul><li><tt>FULLTEXT(emails\, "body"\, "+this,+text,+document")</tt> will return all documents that contain all the mentioned words. Note: specifying the <tt>+</tt> symbols is optional here.</li>
</ul>

<ul><li><tt>FULLTEXT(emails\, "body"\, "banana,|apple")</tt> will return all documents that contain either (or both) words <tt>banana</tt> or <tt>apple</tt>.</li>
</ul>

<ul><li><tt>FULLTEXT(emails\, "body"\, "banana,-apple")</tt> will return all documents that contain the word <tt>banana</tt> but do not contain the word <tt>apple</tt>.</li>
</ul>

<ul><li><tt>FULLTEXT(emails\, "body"\, "banana,pear,-cranberry")</tt> will return all documents that contain both the words <tt>banana</tt> and <tt>pear</tt> but do not contain the word <tt>cranberry</tt>.</li>
</ul>
No precedence of logical operators will be honored in a fulltext query. The query will simply be evaluated from left to right.</li>
</ul>


Note: the <tt>FULLTEXT</tt> function requires the collection  <tt>collection</tt> to have a fulltext index on <tt>attribute</tt>. If no fulltext index is available, this function will fail with an error.

<a name="1AqlFunctionsGraph"></a>

#### Graph functions

AQL has the following functions to traverse graphs:


<ul><li> <tt>PATHS(<tt>vertexcollection</tt>,  <tt>edgecollection</tt>,  <tt>direction</tt>,  <tt>followcycles</tt>) </tt>: returns a list of paths through the graph defined by the nodes in the collection  <tt>vertexcollection</tt> and edges in the collection  <tt>edgecollection</tt>. For each vertex in  <tt>vertexcollection</tt>, it will determine the paths through the graph depending on the value of  <tt>direction</tt>:
<ul><li><tt>"outbound"</tt>: follow all paths that start at the current vertex and lead to another vertex</li>
<li><tt>"inbound"</tt>: follow all paths that lead from another vertex to the current vertex</li>
<li><tt>"any"</tt>: combination of <tt>"outbound"</tt> and <tt>"inbound"</tt>. The default value for  <tt>direction</tt> is <tt>"outbound"</tt>. If  <tt>followcycles</tt> is true, cyclic paths will be followed as well. This is turned off by default.</li>
</ul>
The result of the function is a list of paths. Paths of length 0 will also be returned. Each path is a document consisting of the following attributes:
<ul><li><tt>vertices</tt>: list of vertices visited along the path</li>
<li><tt>edges</tt>: list of edges visited along the path (might be empty)</li>
<li><tt>source</tt>: start vertex of path</li>
<li><tt>destination</tt>: destination vertex of path</li>
</ul>
</li>
</ul>


Example calls: 

    PATHS(friends, friendrelations, "outbound", false)
    
    FOR p IN PATHS(friends, friendrelations, "outbound") 
      FILTER p.source._id == "123456/123456" && LENGTH(p.edges) == 2
      RETURN p.vertices[*].name



<ul><li> <tt>TRAVERSAL(<tt>vertexcollection</tt>,  <tt>edgecollection</tt>,  <tt>startVertex</tt>,  <tt>direction</tt>,  <tt>options</tt>) </tt>: traverses the graph described by  <tt>vertexcollection</tt> and  <tt>edgecollection</tt>, starting at the vertex identified by id  <tt>startVertex</tt>. Vertex connectivity is specified by the  <tt>direction</tt> parameter:
<ul><li><tt>"outbound"</tt>: vertices are connected in <tt>_from</tt> to <tt>_to</tt> order</li>
<li><tt>"inbound"</tt>: vertices are connected in <tt>_to</tt> to <tt>_from</tt> order</li>
<li><tt>"any"</tt>: vertices are connected in both <tt>_to</tt> to <tt>_from</tt> and in <tt>_from</tt> to <tt>_to</tt> order</li>
</ul>
Additional options for the traversal can be provided via the  <tt>options</tt> document:
<ul><li><tt>strategy</tt>: defines the traversal strategy. Possible values are <tt>depthfirst</tt> and <tt>breadthfirst</tt>. Defaults to <tt>depthfirst</tt></li>
<li><tt>order</tt>: defines the traversal order: Possible values are <tt>preorder</tt> and <tt>postorder</tt>. Defaults to <tt>preorder</tt></li>
<li><tt>itemOrder</tt>: Defines the level item order. Can be <tt>forward</tt> or <tt>backward</tt>. Defaults to <tt>forward</tt></li>
<li><tt>minDepth</tt>: Minimum path depths for vertices to be included. This can be used to include only vertices in the result that are found after a certain minimum depth. Defaults to 0.</li>
<li><tt>maxDepth</tt>: Maximum path depth for sub-edges expansion. This can be used to limit the depth of the traversal to a sensible amount. This should especially be used for big graphs to limit the traversal to some sensible amount, and for graphs containing cycles to prevent infinite traversals. The maximum depth defaults to 256, with the chance of this value being non-sensical. For several graphs, a much lower maximum depth is sensible, whereas for other, more list-oriented graphs a higher depth should be used.</li>
<li><tt>paths</tt>: if <tt>true</tt>, the paths encountered during the traversal will also be returned along with each traversed vertex. If <tt>false</tt>, only the encountered vertices will be returned.</li>
<li><tt>uniqueness</tt>: an optional document with the following properties:
<ul><li><tt>vertices</tt>:
<ul><li><tt>none</tt>: no vertex uniqueness is enforced</li>
<li><tt>global</tt>: a vertex may be visited at most once. This is the default.</li>
<li><tt>path</tt>: a vertex is visited only if not already contained in the current traversal path</li>
</ul>
</li>
<li><tt>edges</tt>:
<ul><li><tt>none</tt>: no edge uniqueness is enforced</li>
<li><tt>global</tt>: an edge may be visited at most once. This is the default.</li>
<li><tt>path</tt>: an edge is visited only if not already contained in the current traversal path</li>
</ul>
</li>
</ul>
</li>
<li><tt>followEdges</tt>: an optional list of example edge documents that the traversal will expand into. If no examples are given, the traversal will follow all edges. If one or many edge examples are given. The traversal will only follow an edge if it matches at least one of the specified examples.</li>
</ul>
The result of the TRAVERSAL function is a list of traversed points. Each point is a document consisting of the following properties:
<ul><li><tt>vertex</tt>: the vertex at the traversal point</li>
<li><tt>path</tt>: The path history for the traversal point. The path is a document with the properties <tt>vertices</tt> and <tt>edges</tt>, which are both lists.</li>
</ul>
</li>
</ul>


Example calls: 

    TRAVERSAL(friends, friendrelations, "friends/john", "outbound", {
      strategy: "depthfirst",
      order: "postorder",
      itemOrder: "backward",
      maxDepth: 6,
      trackPaths: true
    })
    
    TRAVERSAL(friends, friendrelations, "friends/john", "outbound", {
      strategy: "breadthfirst",
      order: "preorder",
      itemOrder: "forward",
      followEdges: [ { type: "knows" }, { state: "FL" } ]
    })



<ul><li> <tt>TRAVERSAL_TREE(<tt>vertexcollection</tt>,  <tt>edgecollection</tt>,  <tt>startVertex</tt>,  <tt>direction</tt>,  <tt>connectName</tt>,  <tt>options</tt>) </tt>: traverses the graph described by  <tt>vertexcollection</tt> and  <tt>edgecollection</tt>, starting at the vertex identified by id  <tt>startVertex</tt> and creates a hierchical result. Vertex connectivity is establish by inserted an attribute which has the name specified via the  <tt>connectName</tt> parameter. Connected vertices will be placed in this attribute as a list.The  <tt>options</tt> are the same as for the <tt>TRAVERSAL</tt> function, except that the result will be set up in a way that resembles a depth-first, pre-order visitation result. Thus, the <tt>strategy</tt> and <tt>order</tt> attributes of the  <tt>options</tt> attribute will be ignored.</li>
</ul>


Example calls: 

    TREE(friends, friendrelations, "friends/john", "outbound", "likes", { 
      itemOrder: "forward"
    })


When using one of AQL's graph functions please make sure that the graph does not contain cycles, or that you at least specify some maximum depth or uniqueness criteria for a traversal.

If no bounds are set, a traversal might run into an endless loop in a cyclic graph or sub-graph, and even in a non-cyclic graph, traversing far into the graph might consume a lot of processing time and memory for the result set.


<ul><li> <tt>EDGES(<tt>edgecollection</tt>,  <tt>startvertex</tt>,  <tt>direction</tt>,  <tt>edgeexamples</tt>) </tt>: return all edges connected to the vertex  <tt>startvertex</tt> as a list. The possible values for  <tt>direction</tt> are:
<ul><li><tt>outbound</tt>: return all outbound edges</li>
<li><tt>inbound</tt>: return all inbound edges</li>
<li><tt>any</tt>: return outbound and inbound edges</li>
</ul>
The  <tt>edgeexamples</tt> parameter can optionally be used to restrict the results to specific edge connections only. The matching is then done via the <tt>MATCHES</tt> function. To not restrict the result to specific connections,  <tt>edgeexamples</tt> should be left unspecified.</li>
</ul>


Example calls: 

    EDGES(friendrelations, "friends/john", "outbound")
    EDGES(friendrelations, "friends/john", "any", [ { "$label": "knows" } ])



<ul><li> <tt>NEIGHBORS(<tt>vertexcollection</tt>,  <tt>edgecollection</tt>,  <tt>startvertex</tt>,  <tt>direction</tt>,  <tt>edgeexamples</tt>) </tt>: return all neighbors that are directly connected to the vertex  <tt>startvertex</tt> as a list. The possible values for  <tt>direction</tt> are:
<ul><li><tt>outbound</tt>: return all outbound edges</li>
<li><tt>inbound</tt>: return all inbound edges</li>
<li><tt>any</tt>: return outbound and inbound edges</li>
</ul>
The  <tt>edgeexamples</tt> parameter can optionally be used to restrict the results to specific edge connections only. The matching is then done via the <tt>MATCHES</tt> function. To not restrict the result to specific connections,  <tt>edgeexamples</tt> should be left unspecified.</li>
</ul>


Example calls: 

    NEIGHBORS(friends, friendrelations, "friends/john", "outbound")
    NEIGHBORS(users, usersrelations, "users/john", "any", [ { "$label": "recommends" } ] )


<a name="1AqlFunctionsControl"></a>

#### Control flow functions

AQL offers the following functions to let the user control the flow of operations:


<ul><li> <tt>NOT_NULL(<tt>alternative</tt>, ...) </tt>: returns the first alternative that is not <tt>null</tt>, and <tt>null</tt> if all alternatives are <tt>null</tt> themselves.</li>
</ul>



<ul><li> <tt>FIRST_LIST(<tt>alternative</tt>, ...) </tt>: returns the first alternative that is a list, and <tt>null</tt> if none of the alternatives is a list.</li>
</ul>



<ul><li> <tt>FIRST_DOCUMENT(<tt>alternative</tt>, ...) </tt>: returns the first alternative that is a document, and <tt>null</tt> if none of the alternatives is a document.</li>
</ul>


<a name="1AqlFunctionsMisc"></a>

#### Miscellaneous functions

Finally, AQL supports the following functions that do not belong to any of the other function categories:


<ul><li> <tt>COLLECTIONS()</tt>: returns a list of collections. Each collection is returned as a document with attributes <tt>name</tt> and <tt>_id</tt>.</li>
</ul>



<ul><li> <tt>DOCUMENT(<tt>collection</tt>,  <tt>id</tt>) </tt>: returns the document that id uniquely identified by the  <tt>id</tt>. ArangoDB will try to find the document using the <tt>_id</tt> value of the document in the specified collection. If there is a mismatch between the  <tt>collection</tt> passed and the collection specified in  <tt>id</tt>, then no document will be returned. Additionally, if the  <tt>collection</tt> matches the collection value specified in  <tt>id</tt> but the document cannot be found, no document will be returned. This function also allows  <tt>id</tt> to be a list of ids. In this case, the function will return a list of all documents that could be found.</li>
</ul>


<a name="1AqlOperations"></a>

## High-level operations 

<a name="1AqlOperationFor"></a>

### FOR 

The <tt>FOR</tt> keyword can be to iterate over all elements of a list. The general syntax is: 

    FOR variable-name IN expression


Each list element returned by <tt>expression</tt> is visited exactly once. It is required that <tt>expression</tt> returns a list in all cases. The empty list is allowed, too. The current list element is made available for further processing in the variable specified by <tt>variable-name</tt>. 

    FOR u IN users
      RETURN u


This will iterate over all elements from the list <tt>users</tt> (note: this list consists of all documents from the collection named "users" in this case) and make the current list element available in variable <tt>u</tt>. <tt>u</tt> is not modified in this example but simply pushed into the result using the <tt>RETURN</tt> keyword.

Note: when iterating over collection-based lists as shown here, the order of documents is undefined unless an explicit sort order is defined using a <tt>SORT</tt> statement.

The variable introduced by <tt>FOR</tt> is available until the scope the <tt>FOR</tt> is placed in is closed.

Another example that uses a statically declared list of values to iterate over: 

    FOR year IN [ 2011, 2012, 2013 ]
      RETURN { "year" : year, "isLeapYear" : year % 4 == 0 && (year % 100 != 0 || year % 400 == 0) }


Nesting of multiple <tt>FOR</tt> statements is allowed, too. When <tt>FOR</tt> statements are nested, a cross product of the list elements returned by the individual <tt>FOR</tt> statements will be created. 

    FOR u IN users
      FOR l IN locations
        RETURN { "user" : u, "location" : l }


In this example, there are two list iterations: an outer iteration over the list <tt>users</tt> plus an inner iteration over the list <tt>locations</tt>. The inner list is traversed as many times as there are elements in the outer list. For each iteration, the current values of <tt>users</tt> and <tt>locations</tt> are made available for further processing in the variable <tt>u</tt> and <tt>l</tt>.

<a name="1AqlOperationReturn"></a>

### RETURN 

The <tt>RETURN</tt> statement can (and must) be used to produce the result of a query. It is mandatory to specify a <tt>RETURN</tt> statement at the end of each block in a query, otherwise the query result would be undefined.

The general syntax for <tt>return</tt> is: 

    RETURN expression


The <tt>expression</tt> returned by <tt>RETURN</tt> is produced for each iteration the <tt>RETURN</tt> statement is placed in. That means the result of a <tt>RETURN</tt> statement is always a list (this includes the empty list). To return all elements from the currently iterated list without modification, the following simple form can be used: 

    FOR variable-name IN expression
      RETURN variable-name


As <tt>RETURN</tt> allows specifying an expression, arbitrary computations can be performed to calculate the result elements. Any of the variables valid in the scope the <tt>RETURN</tt> is placed in can be used for the computations.

Note: return will close the current scope and eliminate all local variables in it.

<a name="1AqlOperationFilter"></a>

### FILTER 

The <tt>FILTER</tt> statement can be used to restrict the results to elements that match an arbitrary logical condition. The general syntax is: 

    FILTER condition


<tt>condition</tt> must be a condition that evaluates to either <tt>false</tt> or <tt>true</tt>. If the condition result is false, the current element is skipped, so it will not be processed further and not be part of the result. If the condition is true, the current element is not skipped and can be further processed. 

    FOR u IN users
      FILTER u.active == true && u.age < 39
      RETURN u


In the above example, all list elements from <tt>users</tt> will be included that have an attribute <tt>active</tt> with value <tt>true</tt> and that have an attribute <tt>age</tt> with a value less than <tt>39</tt>. All other elements from <tt>users</tt> will be skipped and not be included the result produced by <tt>RETURN</tt>.

It is allowed to specifiy multiple <tt>FILTER</tt> statements in a query, and even in the same block. If multiple <tt>FILTER</tt> statements are used, their results will be combined with a logical and, meaning all filter conditions must be true to include an element. 

    FOR u IN users
      FILTER u.active == true
      FILTER u.age < 39
      RETURN u


<a name="1AqlOperationSort"></a>

### SORT 

The <tt>SORT</tt> statement will force a sort of the list of already produced intermediate results in the current block. <tt>SORT</tt> allows specifying one or multiple sort criteria and directions. The general syntax is: 

    SORT expression direction


Specifiyng the <tt>direction</tt> is optional. The default (implict) direction for a sort is the ascending order. To explicitly specify the sort direction, the keywords <tt>ASC</tt> (ascending) and <tt>DESC</tt> can be used. Multiple sort criteria can be separated using commas.

Note: when iterating over collection-based lists, the order of documents is always undefined unless an explicit sort order is defined using <tt>SORT</tt>. 

    FOR u IN users
      SORT u.lastName, u.firstName, u.id DESC
      RETURN u


<a name="1AqlOperationLimit"></a>

### LIMIT 

The <tt>LIMIT</tt> statement allows slicing the list of result documents using an offset and a count. It reduces the number of elements in the result to at most the specified number. Two general forms of <tt>LIMIT</tt> are followed: 

    LIMIT count
    LIMIT offset, count


The first form allows specifying only the <tt>count</tt> value whereas the second form allows specifying both <tt>offset</tt> and <tt>count</tt>. The first form is identical using the second form with an <tt>offset</tt> value of <tt>0</tt>.

The <tt>offset</tt> value specifies how many elements from the result shall be discarded. It must be 0 or greater. The <tt>count</tt> value specifies how many elements should be at most included in the result. 

    FOR u IN users
      SORT u.firstName, u.lastName, u.id DESC
      LIMIT 0, 5
      RETURN u


<a name="1AqlOperationLet"></a>

### LET 

The <tt>LET</tt> statement can be used to assign an arbitrary value to a variable. The variable is then introduced in the scope the <tt>LET</tt> statement is placed in. The general syntax is: 

    LET variable-name = expression


<tt>LET</tt> statements are mostly used to declare complex computations and to avoid repeated computations of the same value at multiple parts of a query. 

    FOR u IN users
      LET numRecommendations = LENGTH(u.recommendations)
      RETURN { "user" : u, "numRecommendations" : numRecommendations, "isPowerUser" : numRecommendations >= 10 } 


In the above example, the computation of the number of recommendations is factored out using a <tt>LET</tt> statement, thus avoiding computing the value twice in the <tt>RETURN</tt> statement.

Another use case for <tt>LET</tt> is to declare a complex computation in a subquery, making the whole query more readable. 

    FOR u IN users
      LET friends = (
        FOR f IN friends 
          FILTER u.id == f.userId
          RETURN f
      )
      LET memberships = (
        FOR m IN memberships
          FILTER u.id == m.userId
          RETURN m
      )
      RETURN { "user" : u, "friends" : friends, "numFriends" : LENGTH(friends), "memberShips" : memberships }


<a name="1AqlOperationCollect"></a>

### COLLECT 

The <tt>COLLECT</tt> keyword can be used to group a list by one or multiple group criteria. The two general syntaxes for <tt>COLLECT</tt> are: 

    COLLECT variable-name = expression
    COLLECT variable-name = expression INTO groups


The first form only groups the result by the defined group criteria defined by <tt>expression</tt>. In order to further process the results produced by <tt>COLLECT</tt>, a new variable (specified by <tt>variable-name</tt> is introduced. This variable contains the group value.

The second form does the same as the first form, but additionally introduces a variable (specified by <tt>groups</tt>) that contains all elements that fell into the group. Specifying the <tt>INTO</tt> clause is optional- 

    FOR u IN users
      COLLECT city = u.city INTO g
      RETURN { "city" : city, "users" : g }


In the above example, the list of <tt>users</tt> will be grouped by the attribute <tt>city</tt>. The result is a new list of documents, with one element per distinct <tt>city</tt> value. The elements from the original list (here: <tt>users</tt>) per city are made available in the variable <tt>g</tt>. This is due to the <tt>INTO</tt> clause.

<tt>COLLECT</tt> also allows specifying multiple group criteria. Individual group criteria can be separated by commas. 

    FOR u IN users
      COLLECT first = u.firstName, age = u.age INTO g
      RETURN { "first" : first, "age" : age, "numUsers" : LENGTH(g) }


In the above example, the list of <tt>users</tt> is grouped by first names and ages first, and for each distinct combination of first name and age, the number of users found is returned.

Note: the <tt>COLLECT</tt> statement eliminates all local variables in the current scope. After <tt>COLLECT</tt> only the variables introduced by <tt>COLLECT</tt> itself are available.

<a name="1AqlAdvanced"></a>

## Advanced features 

<a name="1AqlSubqueries"></a>

### Subqueries 

Whereever an expression is allowed in AQL, a subquery can be placed. A subquery is a query part that can introduce its own local variables without affecting variables and values in its outer scope(s).

It is required that subqueries be put inside parentheses <tt>(</tt> and <tt>)</tt> to explicitly mark their start and end points: 

    FOR u IN users
      LET recommendations = ( 
        FOR r IN recommendations
          FILTER u.id == r.userId
          SORT u.rank DESC
          LIMIT 10
          RETURN r
      )
      RETURN { "user" : u, "recommendations" : recommendations }
    
    FOR u IN users
      COLLECT city = u.city INTO g
      RETURN { "city" : city, "numUsers" : LENGTH(g), "maxRating": MAX(
        FOR r IN g 
          RETURN r.user.rating
      ) }


Subqueries might also include other subqueries themselves.

<a name="1AqlExpansion"></a>

### Variable expansion 

In order to access a named attribute from all elements in a list easily, AQL offers the shortcut operator <tt>[\*]</tt> for variable expansion.

Using the <tt>[\*]</tt> operator with a variable will iterate over all elements in the variable thus allowing to access a particular attribute of each element. It is required that the expanded variable is a list. The result of the <tt>[\*]</tt> operator is again a list. 

    FOR u IN users
      RETURN { "user" : u, "friendNames" : u.friends[*].name }


In the above example, the attribute <tt>name</tt> is accessed for each element in the list <tt>u.friends</tt>. The result is a flat list of friend names, made available as the attribute <tt>friendNames</tt>. 


