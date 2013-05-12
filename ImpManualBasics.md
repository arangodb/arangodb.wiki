# ArangoDB Importer

 <a href="DbaManual">prev</a> | <a href="Home">home</a> | <a href="InstallManual">next</a>




<ul><li><a href="ImpManualBasics">ArangoDB Importer</a>
<ul><li><a href="ImpManualBasics#wiki-1ImpManualBasicsJson">Importing JSON-encoded Data </a></li>
<li><a href="ImpManualBasics#wiki-1ImpManualBasicsCsv">Importing CSV Data </a></li>
<li><a href="ImpManualBasics#wiki-1ImpManualBasicsTsv">Importing TSV Data </a> </li>
</ul>
</li>
</ul>


 This manual describes the ArangoDB importer <em>arangoimp</em>, which can be used for bulk imports.

The most convenient method to import a lot of data into ArangoDB is to use the <tt>arangoimp</tt> command-line tool. It allows you to import data records from a file into an existing database collection.

It is possible to import document keys with the documents using the <tt>_key</tt> attribute. When importing into an edge collection, it is mandatory that all imported documents have the <tt>_from</tt> and <tt>_to</tt> attributes, and that they contain valid references.

Let's assume you want to import user records into an existing collection named "users" on the server.

<a name="1ImpManualBasicsJson"></a>

## Importing JSON-encoded Data 

Let's further assume the import at hand is encoded in JSON. We'll be using these example user records to import:



    { "name" : { "first" : "John", "last" : "Connor" }, "active" : true, "age" : 25, "likes" : [ "swimming"] }
    { "name" : { "first" : "Jim", "last" : "O'Brady" }, "age" : 19, "likes" : [ "hiking", "singing" ] }
    { "name" : { "first" : "Lisa", "last" : "Jones" }, "dob" : "1981-04-09", "likes" : [ "running" ] }


To import these records, all you need to do is to put them into a file (with one line for each record to import) and run the following command: 

    ./arangoimp --file "data.json" --type json --collection "users"


This will transfer the data to the server, import the records, and print a status summary. To show the intermediate progress during the import process, the option <tt>--progress</tt> can be added. This option will show the percentage of the input file that has been sent to the server. This will only be useful for big import files. 

    ./arangoimp --file "data.json" --type json --collection "users" --progress true


By default, the endpoint <tt>tcp://127.0.0.1:8529</tt> will be used. If you want to specify a different endpoint, you can use the --server.endpoint option. You probably want to specify a database user and password as well. You can do so by using the options --server.username and --server.password. If you do not specify a password, you will be prompted for one. 

    ./arangoimp --server.endpoint tcp://127.0.0.1:8529 --server.username root --file "data.json" --type json --collection "users"


Note that the collection (<tt>users</tt> in this case) must already exist or the import will fail. If you want to create a new collection with the import data, you need to specify the <tt>--create-collection</tt> option. Note that it is only possible to create a document collection using the <tt>--create-collection</tt> flag. 

    ./arangoimp --file "data.json" --type json --collection "users" --create-collection true


As the import file already contains the data in JSON format, attribute names and data types are fully preserved. As can be seen in the example data, there is no need for all data records to have the same attribute names or types. Records can be inhomogenous.

<a name="1ImpManualBasicsCsv"></a>

## Importing CSV Data 

<em>arangoimp</em> also offers the possibility to import data from CSV files. This comes handy when the data at hand is in CSV format already and you don't want to spend time converting them to JSON for the import.

To import data from a CSV file, make sure your file contains the attribute names in the first row. All the following lines in the file will be interpreted as data records and will be imported.

The CSV import requires the data to have a homogenuous structure. All records must have exactly the same amount of columns as there are headers.

The cell values can have different data types though. If a cell does not have any value, it can be left empty in the file. These values will not be imported so the attributes will not "be there" in document created. Values enclosed in quotes will be imported as strings, so to import numeric values, boolean values or the null value, don't enclose the value into the quotes in your file.

We'll be using the following import for the CSV import:



    "first","name","age","active","dob"
    "John","Connor",25,true,
    "Jim","O'Brady",19,,
    "Lisa","Jones",,,"1981-04-09"


The command line to execute the import then is: 

    arangoimp --file "data.csv" --type csv --collection "users"


Note that the quote and separator characters can be adjusted via the <tt>--quote</tt> and <tt>--separator</tt> arguments when invoking <em>arangoimp</em>. The importer supports Windows (CRLF) and Unix (LF) line breaks.

<a name="1ImpManualBasicsTsv"></a>

## Importing TSV Data 

You may also import tab-separated values (TSV) from a file. This format is very simple: every line in the file represents a data record. There is no quoting or escaping. That also means that the separator character (which defaults to the tabstop symbol) must not be used anywhere in the actual data.

As with CSV, the first line in the TSV file must contain the attribute names, and all lines must have an identical number of values.

If a different separator character or string should be used, it can be specified with the <tt>--separator</tt> argument.

An example command line to execute the TSV import is: 

    arangoimp --file "data.tsv" --type tsv --collection "users" __~3__ 


