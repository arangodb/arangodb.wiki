# Pagination

<a name="1LimitOperator"></a>
## The Limit Operator

If, for example, you display the result of a user search, then you are
in general not interested in the completed result set, but only the
first 10 documents. In this case, you can the <tt>limit</tt> operator.
This operators works like LIMIT in MySQL, it specifies a maximal number
of documents to return.

    > db.examples.limit(5);
    { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    { "age" : 6, "name" : "Name6", "first_name" : "Yes", "_id" : "9496015:11388789" }
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 25, "name" : "Name25", "first_name" : "Yes", "_id" : "9496015:12633973" }

<b>limit(<em>number</em>)</b>

Limits a result to the first <em>number</em> documents. Specifying a
limit of <tt>0</tt> returns no documents at all. If you do not need a
limit, just do not add the limit operator. If you specifiy a negtive
limit of <tt>-n</tt>, this will return the last <tt>n</tt> documents
instead.

    avocado> db.five.all();
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

    avocado> db.five.all().limit(2);
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }

    avocado> db.five.all().limit(-2);
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

The corresponding AQL query would be:

    aql> select x from five;
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

    aql> select x from five limit 2;
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }

    aql> select x from five limit -2;
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

<a name="1SkipOperator"></a>
## The Skip Operator

<tt>skip</tt> used together with <tt>limit</tt> can be used to implement
pagination. The <tt>skip</tt> operator skips over the first n documents.
So, in order to create result pages with 10 result documents per page,
you can use <tt>skip(n \* 10).limit(10)</tt> to access the n.th page.

    > n = 0; db.examples.skip(n * 5).limit(5);
    { "age" : 2, "name" : "Name2", "first_name" : "Yes", "_id" : "9496015:11126645" }
    { "age" : 8, "name" : "Name8", "first_name" : "Yes", "_id" : "9496015:11519861" }
    { "age" : 6, "name" : "Name6", "first_name" : "Yes", "_id" : "9496015:11388789" }
    { "age" : 30, "name" : "Meier", "first_name" : "Hugo", "_id" : "9496015:10733429" }
    { "age" : 25, "name" : "Name25", "first_name" : "Yes", "_id" : "9496015:12633973" }

    > n = 1; db.examples.skip(n * 5).limit(5);
    { "age" : 27, "name" : "Name27", "first_name" : "Yes", "_id" : "9496015:12765045" }
    { "age" : 29, "name" : "Name29", "first_name" : "Yes", "_id" : "9496015:12896117" }
    { "age" : 0, "name" : "Name0", "first_name" : "Yes", "_id" : "9496015:10995573" }
    { "age" : 40, "name" : "Meier", "first_name" : "Alfred", "_id" : "9496015:10864501" }
    { "age" : 20, "name" : "Name20", "first_name" : "Yes", "_id" : "9496015:12306293" }

    > n = 3; db.examples.skip(n * 5).limit(5);
    { "age" : 16, "name" : "Name16", "first_name" : "Yes", "_id" : "9496015:12044149" }
    { "age" : 14, "name" : "Name14", "first_name" : "Yes", "_id" : "9496015:11913077" }
    { "age" : 3, "name" : "Name3", "first_name" : "Yes", "_id" : "9496015:11192181" }
    { "age" : 1, "name" : "Name1", "first_name" : "Yes", "_id" : "9496015:11061109" }
    { "age" : 7, "name" : "Name7", "first_name" : "Yes", "_id" : "9496015:11454325" }

<b>skip(<em>number</em>)</b>

Skips the first <em>number</em> documents.

    avocado> db.five.all();
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

    avocado> db.five.all().skip(2);
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

The corresponding AQL query would be:

    aql> select x from five;
    { "doc" : 2, "_id" : "5961858:7272578" }
    { "doc" : 4, "_id" : "5961858:7403650" }
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }

    aql> select x from five skip 2;
    { "doc" : 3, "_id" : "5961858:7338114" }
    { "doc" : 1, "_id" : "5961858:7207042" }
    { "doc" : 5, "_id" : "5961858:7469186" }
