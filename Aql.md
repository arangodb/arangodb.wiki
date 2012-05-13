# ArangoDB Query Language (AQL)

<a name="1AqlPurpose"></a>

## Purpose

The ArangoDB query language (AQL) can be used to retrieve data that is stored in ArangoDB. The general workflow is as follows:<ul><li>a client application ships an AQL query to the ArangoDB server. The query text contains everything ArangoDB needs to compile the result set.</li><li>ArangoDB will parse the query, execute it and compile the results. If the query is invalid or cannot be executed, the server will return an error that the client can process and react to. If the query can be executed successfully, the server will return the query results to the client</li></ul>


AQL is mainly a declarative language, meaning that in a query it is expressed what result should be achieved and not how. AQL aims to be human- readable and therefore uses keywords from the English language.

In its purpose, AQL is similar to the Structured Query Language (SQL), but the languages have major syntactic differences. Furthermore, to avoid any confusion between the two languages, the keywords in AQL have been chosen to be different from the keywords used in SQL.

<a name="1AqlBasics"></a>

## Language basics

<a name="1AqlWhitespace"></a>

### Whitespace

Whitespace can be used in the query text to increase its readability. However, for the parser any whitespace (spaces, carriage returns, line feeds, and tab stops) does not have any special meaning except that it separates individual tokens in the query. Whitespace within strings or names must be enclosed in quotes in order to be preseved.

<a name="1AqlKeywords"></a>

### Keywords

On the top level, AQL offers the following operations:<ul><li>FOR: list iteration</li><li>RETURN: results projection</li><li>FILTER: results filtering</li><li>SORT: result sorting</li><li>LIMIT: result slicing</li><li>LET: variable assignment</li><li>COLLECT: result grouping</li></ul>


Each of the above operations can be initiated in a query by using a keyword of the same name. An AQL query can (and typically does) consist of multiple of the above operations.

An example AQL query might look like this:     FOR u IN users
      FILTER u.type == "newbie" && u.active == true
      RETURN u.name


In this example query, the terms <tt>FOR</tt>, <tt>FILTER</tt>, and <tt>RETURN</tt> initiate the higher-level operation according to their name. These terms are also keywords, meaning that they have a special meaning in the language.

For example, the query parser will use the keywords to find out which high-level operations to execute. That also means keywords can only be used at certains locations in a query. This also makes all keywords reserved words that must not be used for other purposes than they are intended for.

For example, it is not possible to use a keyword as a collection or attribute name. If a collection or attribute need to have the same name as a keyword, the collection or attribute name needs to be quoted.

Keywords are case-insensitive, meaning they can be specified in lower, upper, or mixed case in queries. In this documentation, all keywords are written in upper case to make them distinguishable from other query parts.

In addition to the higher-level operations keywords, there are other keywords. The current list of keywords is:<ul><li>FOR</li><li>RETURN</li><li>FILTER</li><li>SORT</li><li>LIMIT</li><li>LET</li><li>COLLECT</li><li>ASC</li><li>DESC</li><li>IN</li><li>INTO</li><li>NULL</li><li>TRUE</li><li>FALSE</li></ul>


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

Allowed characters in collection names are the letters <tt>a</tt> to <tt>z</tt> (both in lower and upper case) and the numbers <tt>0</tt> to <tt>9</tt> and the the underscore (<tt>_</tt>) symbol. A collection name must start with either a letter or a number, but not with an underscore.

<a name="1AqlAttributeNames"></a>

#### Attribute names

When referring to attributes of documents from a collection, the fully qualified attribute name must be used. This is because multiple collections with ambigious attribute names might be used in a query. To avoid any ambiguity, it is not allowed to refer to an unqualified attribute name.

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

The following data types exist in AQL:<ul><li>null: an empty value, also: the absence of a value</li><li>bool: boolean truth value with possible values <tt>false</tt> and <tt>true</tt></li><li>number: signed (real) number</li><li>string: UTF-8 encoded text value</li><li>list: sequence of values, referred to by their positions</li><li>document: sequence of values, referred to by their names</li></ul>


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

String literals must be enclosed in single or double quotes. If the used quote character is to be used itself within the string literal, it must be escaped using the backslash (<tt>\\</tt>) symbol. Backslash literals themselves also be escaped using a backslash.

    "yikes!"
    "don\'t know"
    "this is a longer string."
    "the path separator on Windows is \\\\"
    
    \'yikes!\'
    \'don\\\'t know\'
    \'this is a longer string."
    \'the path separator on Windows is \\\\\'


All string literals must be UTF-8 encoded. It is currently not possible to use arbitrary binary data if it is not UTF-8 encoded. A workaround to use binary data is to encode the data using base64 or other algorithms on the application side before storing, and decoding it on application side after retrieval.

<a name="1AqlCompoundLists"></a>

#### Lists

AQL supports two compound types:<ul><li>lists: a composition of unnamed values, each accessible by their positions</li><li>documents: a composition of named values, each accessible by their names</li></ul>


The first supported compound type is the list type. Lists are effectively sequences of (unnamed/anonymous) values. Individual list elements can be accessed by their positions. The order of elements in a list is important.

An <tt>list-declaration</tt> starts with the <tt>[</tt> symbol and ends with the <tt>]</tt> symbol. A <tt>list-declaration</tt> contains zero or many <tt>expression</tt>s, seperated from each other with the <tt>,</tt> symbol.

In the easiest case, a list is empty and thus looks like:

    [ ]


List elements can be any legal <tt>expression</tt> values. Nesting of lists is supported.

    [ 1, 2, 3 ]
    [ -99, "yikes!", [ true, [ "no"], [ ] ], 1 ]
    [ [ "fox", "marshal" ] ] 


<a name="1AqlCompoundDocuments"></a>

#### Documents

The other supported compound type is the document type. Documents are a composition of zero to many attributes. Each attribute is a name/value pair. Document attributes can be accessed individually by their names.

Document declarations start with the <tt>{</tt> symbol and end with the <tt>}</tt> symbol. A document contains zero to many attribute declarations, seperated from each other with the <tt>,</tt> symbol. In the simplest case, a document is empty. Its declaration would then be:

    { }


Each attribute in a document is a name/value pair. Name and value of an attribute are separated using the <tt>:</tt> symbol.

The attribute name is mandatory and must be specified as a quoted or unquoted string. If a keyword is to be used as an attribute name, the name must be quoted.

Any valid expression can be used as an attribute value. That also means nested documents can be used as attribute values

    { name : "Peter" }
    { "name" : "Vanessa", "age" : 15 }
    { "name" : "John", likes : [ "Swimming", "Skiing" ], "address" : { "street" : "Cucumber lane", "zip" : "94242" } }


<a name="1AqlParameter"></a>

### Bind parameters

AQL supports the usage of bind parameters, thus allowing to separate the query text from literal values used in the query. It is good practice to separate the query text from the literal values because this will prevent (malicious) injection of keywords and other collection names into an existing query. This injection would be dangerous because it might change the meaning of an existing query.

Using bind parameters, the meaning of an existing query cannot be changed. Bind parameters can be used everywhere in a query where literals can be used.

The syntax for bind parameters is <tt>@name</tt> where <tt>name</tt> is the actual parameter name. The bind parameter values need to be passed when the query is executed, but not as part of the query text but in a separate data structure.

    FOR u IN users
      FILTER u.id == @id && u.name == @name
      RETURN u


<a name="1AqlOperators"></a>

### Operators

AQL supports a number of operators that can be used in expressions. There are comparison, logical, and arithmetic operators.

<a name="1AqlOperatorsComp"></a>

#### Comparison operators

The following comparison operators are supported:

<ul><li><tt>==</tt> equality</li><li><tt>!=</tt> inequality</li><li><tt><</tt> less than</li><li><tt><=</tt> less or equal</li><li><tt>></tt> greater than</li><li><tt>>=</tt> greater or equal</li><li><tt>in</tt> test if a value is contained in a list</li></ul>


The <tt>in</tt> operator expects the second operand to be of type list. All other operators accept any data types for the first and second operands.

Each of the comparison operators returns a boolean value if the comparison can be evaluated and returns <tt>true</tt> if the comparison evaluates to true, and <tt>false</tt> otherwise.

When comparing two operands using one of the above operators, both values and data types are taken into account. The compared operands are first compared by their data types, and only by their data values if the operands have the same data types.

The following type order is used when comparing data types:

    null < false < true < number < string < list < document


This means <tt>null</tt> is the smallest type, and <tt>document</tt> is the type with the highest order. If the compared operands have a different type, then the comparison result is determined and the comparison is finished.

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


If the two compared operands have the same data types, then the operands values are compared. For the primitive types (null, boolean, number, and string), the value comparison is simple. For compound, types the following special rules are applied:

Two list values are compared by comparing their individual elements position by position, starting at the first element. For each position, the element types are compared first. If the types are not equal, the comparison result is determined, and the comparison is finished. If the types are equal, then the values of the two elements are compared. If one of the lists is finished and the other list still has an element at a compared position, then <tt>null</tt> will be used as the element value of the fully traversed list.

If a list element is itself a compound value (a list or a document), then the comparison algorithm will check the element's sub values recursively. element's sub elements are compared recursively.

    [ ] < [ 0 ]
    [ 1 ] < [ 2 ]
    [ 1, 2 ] < [ 2 ]
    [ 99, 99 ] < [ 100 ]
    [ false ] < [ true ]
    [ false, 1 ] < [ false, '' ]


Two documents operands are compared by checking attribute names and value. The attribute names are compared first. Before attribute names are compared, a combined list of all attribute names from both operands is created and sorted. This means that the order in which attributes are declared in a document is not relevant for comparing documents.

The combined list of attribute names is then traversed, and the respective attributes from the two compared operands are then looked up. If one of the documents does not have an attribute with the sought name, its attribute value for the comparison is considered to be <tt>null</tt>. If the attribute is found in both compared, documents, the usual data type and data value comparison is performed as described before.

    [ ] < [ 0 ]
    [ 1 ] < [ 2 ]
    [ 1, 2 ] < [ 2 ]
    [ 99, 99 ] < [ 100 ]
    [ false ] < [ true ]
    [ false, 1 ] < [ false, '' ]


<a name="1AqlOperatorsLogical"></a>

#### Logical operators

The following logical operators are supported:

<ul><li><tt>&&</tt> logical and operator</li><li><tt>||</tt> logical or operator</li><li><tt>!</tt> logical not/negation operator</li></ul>


    u.age > 15 && u.address.city != ""
    true || false
    !u.isInvalid


The <tt>&&</tt>, <tt>||</tt>, and !<tt>\\!</tt> operators expect their input operands to be boolean values each. If a non-boolean operand is used, the operation will fail with an error. In case all operands are valid, the result of each logical operator is a boolean value.

Both the <tt>&&</tt> and <tt>||</tt> operators use short-circuit evaluation and only evaluate the second operand if the result of the operation cannot be determined by checking the first operand alone.

<a name="1AqlOperatorsArithmetic"></a>

#### Arithmetic operators

AQL supports the following arithmetic operators:

<ul><li><tt>+</tt> addition</li><li><tt>-</tt> subtraction</li><li><tt>*</tt> multiplication</li><li><tt>/</tt> division</li><li><tt>%</tt> modulus</li></ul>


These operators work with numeric operands only. Invoking any of the operators with non-numeric operands will result in an error. An error will also be raised for some other edge cases as division by zero, numeric over- or underflow etc. If both operands are numeric and the computation result is also valid, the result will be returned as a numeric value.

The unary plus and unary minus are supported as well.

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

<ul><li><tt>? :</tt> ternary operator</li><li><tt>||</tt> logical or</li><li><tt>&&</tt> logical and</li><li><tt>==</tt>, <tt>!=</tt> equality and inequality</li><li><tt>in</tt> in operator</li><li><tt><</tt>, <tt><=</tt>, <tt>>=</tt>, <tt>></tt> less than, less equal, greater equal, greater than</li><li><tt>+</tt>, <tt>-</tt> addition, subtraction</li><li><tt>*</tt>, <tt>/</tt>, <tt>%</tt> multiplication, division, modulus</li><li><tt>!</tt>, <tt>+</tt>, <tt>-</tt> logical negation, unary plus, unary minus</li><li><tt>[*]</tt> expansion</li><li><tt>()</tt> function call</li><li><tt>.</tt> member access</li><li><tt>[]</tt> indexed value access</li></ul>


Parentheses (<tt>(</tt> and <tt>)</tt>) can be used to enforce a different evaluation order.

<a name="1AqlFunctions"></a>

### Functions

TODO

<a name="1AqlTypeCasting"></a>

### Type casting

TODO

<a name="1AqlOperations"></a>

## High-level operations

<a name="1AqlOperationFor"></a>

### For

<a name="1AqlOperationReturn"></a>

### Return

<a name="1AqlOperationFilter"></a>

### Filter

<a name="1AqlOperationSort"></a>

### Sort

<a name="1AqlOperationLimit"></a>

### Limit

<a name="1AqlOperationLet"></a>

### Let

<a name="1AqlOperationCollect"></a>

### Collect


