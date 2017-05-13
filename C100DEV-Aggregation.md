- The analogy between the aggregation pipeline and UNIX pipes
- Each aggregation stage operator and its semantics
- How documents enter the pipeline, are pass from one stage to another, and returned when the pipeline completes

- The aggregation framework in MongoDB is based on the idea of UNIX pipelining. Each stage done job. A stage accepts a list of documents as input, manipulates the data in some way, and emits output documents, passing them to the next stage.

### Aggregation Stages
- All aggregation stage operators
- The semantics of each stage operator
- The output of each stage of operator
- How to assemble aggregation pipelines to perform specific tasks. Note: the best way to prepare for these types of questions is practice.


- Stages of an aggregation pipeline:
$project: Reshaping of the document : 1-1

$match: Filter document : N-1

$group: aggregate ($sum, $count.. etc) : N-1

$sort : sorting 1-1

$skip: skips the specified number of documents: N-1

$limit: limits the number of documents: N-1

$unwind: normalize: 1-N

$out: output: 1-1

- These stages can appear more than one time the pipeline. It can also apprear in differnt order.


- **$project** 
<pre>
Query1:db.inventories.find()
{ "_id" : 1, "sku" : "abc", "description" : "product 1", "instock" : 120 }
{ "_id" : 2, "sku" : "def", "description" : "product 2", "instock" : 80 }
{ "_id" : 3, "sku" : "ijk", "description" : "product 3", "instock" : 60 }
{ "_id" : 4, "sku" : "jkl", "description" : "product 4", "instock" : 70 }
{ "_id" : 5, "sku" : "xyz", "description" : "product 5", "instock" : 200 }

Query2: db.inventories.aggregate([{$project:{_id:0,sku:1}}])
{ "sku" : "abc" }
{ "sku" : "def" }
{ "sku" : "ijk" }
{ "sku" : "jkl" }
{ "sku" : "xyz" }

Query3: db.inventories.aggregate([{$project:{sku:1}}])
{ "_id" : 1, "sku" : "abc" }
{ "_id" : 2, "sku" : "def" }
{ "_id" : 3, "sku" : "ijk" }
{ "_id" : 4, "sku" : "jkl" }
{ "_id" : 5, "sku" : "xyz" }

Query4: db.inventories.aggregate([{$project:{
 _id:0, maker:{$toUpper:"$sku"},  
Details:{ProductName:"$description", 
QuantityK:{$multiply:["$instock",100]}}, 
Name: {$concat:["$sku","-","$description"]} 
}}])

{ "maker" : "ABC", "Details" : { "ProductName" : "product 1", "QuantityK" : 12000 }, "Name" : "abc-product 1" }
{ "maker" : "DEF", "Details" : { "ProductName" : "product 2", "QuantityK" : 8000 }, "Name" : "def-product 2" }
{ "maker" : "IJK", "Details" : { "ProductName" : "product 3", "QuantityK" : 6000 }, "Name" : "ijk-product 3" }
{ "maker" : "JKL", "Details" : { "ProductName" : "product 4", "QuantityK" : 7000 }, "Name" : "jkl-product 4" }
{ "maker" : "XYZ", "Details" : { "ProductName" : "product 5", "QuantityK" : 20000 }, "Name" : "xyz-product 5" }

Query5:
db.bookmarks.find()
{ "_id" : 1, "user" : "1234", "stop" : { "title" : "book1", "author" : "xyz", "page" : 32 } }
{ "_id" : 2, "user" : "7890", "stop" : [ { "title" : "book2", "author" : "abc", "page" : 5 }, { "title" : "book3", "author" : "ijk", "page" : 100 } ] }
{ "_id" : 3, "user" : "7845", "stop" : [ { "title" : "book4", "author" : "lmn", "page" : 15 }, { "title" : "book5", "author" : "pqr", "page" : 150 } ] }

Query6:
db.bookmarks.aggregate([{$project:{_id:0,user:1,stop:1}}])
{ "user" : "1234", "stop" : { "title" : "book1", "author" : "xyz", "page" : 32 } }
{ "user" : "7890", "stop" : [ { "title" : "book2", "author" : "abc", "page" : 5 }, { "title" : "book3", "author" : "ijk", "page" : 100 } ] }
{ "user" : "7845", "stop" : [ { "title" : "book4", "author" : "lmn", "page" : 15 }, { "title" : "book5", "author" : "pqr", "page" : 150 } ] }

Query7:
db.bookmarks.aggregate([{$project:{stop:0}}])
{ "_id" : 1, "user" : "1234" }
{ "_id" : 2, "user" : "7890" }
{ "_id" : 3, "user" : "7845" }
Query8:
db.bookmarks.aggregate([{$project:{"stop.page":0}}])
{ "_id" : 1, "user" : "1234", "stop" : { "title" : "book1", "author" : "xyz" } }
{ "_id" : 2, "user" : "7890", "stop" : [ { "title" : "book2", "author" : "abc" }, { "title" : "book3", "author" : "ijk" } ]}
{ "_id" : 3, "user" : "7845", "stop" : [ { "title" : "book4", "author" : "lmn" }, { "title" : "book5", "author" : "pqr" } ]}
</pre>
<i>
<li>Notice Query2 and 3, if you don't omit the _id field explicitly, then it will be included in the result by default</li>
<li>Notice in Query4, whenever you want the value of a key, it should be in quotes and should begin with $</li>
<li>Query7: get all except</li>
<li>Query8: get all except few fields of embedded document</li>
</i>
<br>

- **$match**
<pre>
Query1: db.articles.find()
{ "_id" : ObjectId("512bc95fe835e68f199c8686"), "author" : "dave", "score" : 80, "views" : 100 }
{ "_id" : ObjectId("512bc962e835e68f199c8687"), "author" : "dave", "score" : 85, "views" : 521 }
{ "_id" : ObjectId("55f5a192d4bede9ac365b257"), "author" : "ahn", "score" : 60, "views" : 1000 }
{ "_id" : ObjectId("55f5a192d4bede9ac365b258"), "author" : "li", "score" : 55, "views" : 5000 }
{ "_id" : ObjectId("55f5a1d3d4bede9ac365b259"), "author" : "annT", "score" : 60, "views" : 50 }
{ "_id" : ObjectId("55f5a1d3d4bede9ac365b25a"), "author" : "li", "score" : 94, "views" : 999 }
{ "_id" : ObjectId("55f5a1d3d4bede9ac365b25b"), "author" : "ty", "score" : 95, "views" : 1000 }

Query2: db.articles.aggregate([{$match :{author:"dave"}}])
{ "_id" : ObjectId("512bc95fe835e68f199c8686"), "author" : "dave", "score" : 80, "views" : 100 }
{ "_id" : ObjectId("512bc962e835e68f199c8687"), "author" : "dave", "score" : 85, "views" : 521 }

Query3: db.articles.aggregate([{$project:{_id:0}},{$match :{author:"dave"}}])
{ "author" : "dave", "score" : 80, "views" : 100 }
{ "author" : "dave", "score" : 85, "views" : 521 }
Query4: db.articles.aggregate([{$project:{_id:0}},{$match:{$or:[{score:{$gt:70,$lt:90}},{views:{$gte:1000}}]}}])
{ "author" : "dave", "score" : 80, "views" : 100 }
{ "author" : "dave", "score" : 85, "views" : 521 }
{ "author" : "ahn", "score" : 60, "views" : 1000 }
{ "author" : "li", "score" : 55, "views" : 5000 }
{ "author" : "ty", "score" : 95, "views" : 1000 }
</pre>
<i>
<li>Query2: get all documents which have author as "dave"</li>
<li>Query3: pipeline demo for $match followed by $project</li>
<li></li>
</i>

- **$text - ?????**
<pre>
Query1: db.article.find()
{ "_id" : 1, "title" : "cakes and ale" }
{ "_id" : 2, "title" : "more cakes" }
{ "_id" : 3, "title" : "bread" }
{ "_id" : 4, "title" : "some cakes" }
{ "_id" : 5, "title" : "fruit cakes" }
{ "_id" : 6, "title" : "rum cakes" }
{ "_id" : 7, "title" : "pudding" }
{ "_id" : 8, "title" : "few cookies" }
Query2: db.article.createIndex( { "$**": "text" } ) 
<b>We would need to create text index to perform $text operation</b>
Query3: db.article.aggregate([{ $match: { $text: { $search: "cake" } } }])
{ "_id" : 1, "title" : "cakes and ale" }
{ "_id" : 5, "title" : "fruit cakes" }
{ "_id" : 6, "title" : "rum cakes" }
{ "_id" : 2, "title" : "more cakes" }
{ "_id" : 4, "title" : "some cakes" }

Query4: db.article.aggregate([{$project:{_id:0}},{$match: { $text: { $search: "cake" } } }]) - 
<b>will result in error since "$match with $text is only allowed as the first pipeline stage".</b>

Query5: db.article.aggregate([{ $match: { $text: { $search: "cake" } } },{$project:{_id:0}}])
{ "title" : "cakes and ale" }
{ "title" : "fruit cakes" }
{ "title" : "rum cakes" }
{ "title" : "more cakes" }
{ "title" : "some cakes" }

Query 6: db.article.aggregate([{ $match: { $text: { $search: "rum cake" } } },{$project:{_id:0}}])
{ "title" : "cakes and ale" }
{ "title" : "fruit cakes" }
{ "title" : "rum cakes" }
{ "title" : "more cakes" }
{ "title" : "some cakes" }

Query7: db.article.aggregate([{ $match: { $text: { $search: "rum cake" } } }, {$sort:{score:{$meta:"textScore"}}}, {$project:{_id:0}}])
{ "title" : "rum cakes" }
{ "title" : "more cakes" }
{ "title" : "some cakes" }
{ "title" : "cakes and ale" }
{ "title" : "fruit cakes" }
</pre>

<i>
<li>Query 6 and 7 the order changes based on the search textscore</li>
</i>

- **$sort**
- The $sort stage has a limit of 100 megabytes of RAM. By default, if the stage exceeds this limit, $sort will produce an error. To allow for the handling of large datasets, set the allowDiskUse option to true to enable $sort operations to write to temporary files.
<pre>
Query1: db.inventories.find()
{ "_id" : 1, "sku" : "abc", "description" : "product 1", "instock" : 120 }
{ "_id" : 2, "sku" : "def", "description" : "product 2", "instock" : 80 }
{ "_id" : 3, "sku" : "ijk", "description" : "product 3", "instock" : 60 }
{ "_id" : 4, "sku" : "jkl", "description" : "product 4", "instock" : 70 }
{ "_id" : 5, "sku" : "xyz", "description" : "product 5", "instock" : 200 }

Query2: db.inventories.aggregate([{$project:{_id:0}} ,{ $sort : { instock : -1, sku: 1 } }] )
{ "sku" : "xyz", "description" : "product 5", "instock" : 200 }
{ "sku" : "abc", "description" : "product 1", "instock" : 120 }
{ "sku" : "def", "description" : "product 2", "instock" : 80 }
{ "sku" : "jkl", "description" : "product 4", "instock" : 70 }
{ "sku" : "ijk", "description" : "product 3", "instock" : 60 }

</pre>

- **$limit**
<pre>
Query1: db.articles.find({},{_id:0})
{ "author" : "dave", "score" : 80, "views" : 100 }
{ "author" : "dave", "score" : 85, "views" : 521 }
{ "author" : "ahn", "score" : 60, "views" : 1000 }
{ "author" : "li", "score" : 55, "views" : 5000 }
{ "author" : "annT", "score" : 60, "views" : 50 }
{ "author" : "li", "score" : 94, "views" : 999 }
{ "author" : "ty", "score" : 95, "views" : 1000 }

Query2: db.articles.aggregate({$project:{_id:0}},{$limit:5})
{ "author" : "dave", "score" : 80, "views" : 100 }
{ "author" : "dave", "score" : 85, "views" : 521 }
{ "author" : "ahn", "score" : 60, "views" : 1000 }
{ "author" : "li", "score" : 55, "views" : 5000 }
{ "author" : "annT", "score" : 60, "views" : 50 }

Query3: db.articles.aggregate({$project:{_id:0}},{$limit:5},{$sort:{views:-1}})
{ "author" : "li", "score" : 55, "views" : 5000 }
{ "author" : "ahn", "score" : 60, "views" : 1000 }
{ "author" : "dave", "score" : 85, "views" : 521 }
{ "author" : "dave", "score" : 80, "views" : 100 }
{ "author" : "annT", "score" : 60, "views" : 50 }

Query4: db.articles.aggregate({$project:{_id:0}},{$sort:{views:-1}},{$limit:5})
{ "author" : "li", "score" : 55, "views" : 5000 }
{ "author" : "ahn", "score" : 60, "views" : 1000 }
{ "author" : "ty", "score" : 95, "views" : 1000 }
{ "author" : "li", "score" : 94, "views" : 999 }
{ "author" : "dave", "score" : 85, "views" : 521 }
</pre>
<i><li>Query3 and 4, the order of the items in the pipeline are important, see how when the order changes the result can possibly change.</li></i>

- **$skip**
<pre>
Query1: db.articles.find({},{_id:0})
{ "author" : "dave", "score" : 80, "views" : 100 }
{ "author" : "dave", "score" : 85, "views" : 521 }
{ "author" : "ahn", "score" : 60, "views" : 1000 }
{ "author" : "li", "score" : 55, "views" : 5000 }
{ "author" : "annT", "score" : 60, "views" : 50 }
{ "author" : "li", "score" : 94, "views" : 999 }
{ "author" : "ty", "score" : 95, "views" : 1000 }

Query2: db.articles.aggregate({$project:{_id:0}},{$skip:5})
{ "author" : "li", "score" : 94, "views" : 999 }
{ "author" : "ty", "score" : 95, "views" : 1000 }

Query3:  db.articles.aggregate({$project:{_id:0}},{$skip:5},{$sort:{views:-1}})
{ "author" : "ty", "score" : 95, "views" : 1000 }
{ "author" : "li", "score" : 94, "views" : 999 }

Query4: db.articles.aggregate({$project:{_id:0}},{$sort:{views:-1}},{$skip:5})
{ "author" : "dave", "score" : 80, "views" : 100 }
{ "author" : "annT", "score" : 60, "views" : 50 }

Query5: db.articles.aggregate({$project:{_id:0}},{$sort:{views:-1}},{$limit:6},{$skip:2})
{ "author" : "ahn", "score" : 60, "views" : 1000 }
{ "author" : "li", "score" : 94, "views" : 999 }
{ "author" : "dave", "score" : 85, "views" : 521 }
{ "author" : "dave", "score" : 80, "views" : 100 }

Query6: db.articles.aggregate({$project:{_id:0}},{$sort:{views:-1}},{$skip:2},{$limit:6})
{ "author" : "ty", "score" : 95, "views" : 1000 }
{ "author" : "li", "score" : 94, "views" : 999 }
{ "author" : "dave", "score" : 85, "views" : 521 }
{ "author" : "dave", "score" : 80, "views" : 100 }
{ "author" : "annT", "score" : 60, "views" : 50 }
</pre>

- **$unwind**
<pre>
Query1: db.stocks.find()
{ "_id" : 1, "item" : "ABC", "sizes" : [ "S", "M", "L" ] }
{ "_id" : 2, "item" : "EFG", "sizes" : [ ] }
{ "_id" : 3, "item" : "IJK", "sizes" : "M" }
{ "_id" : 4, "item" : "LMN" }
{ "_id" : 5, "item" : "XYZ", "sizes" : null }

Query2: db.stocks.aggregate( [ { $unwind: "$sizes" } ] )
{ "_id" : 1, "item" : "ABC", "sizes" : "S" }
{ "_id" : 1, "item" : "ABC", "sizes" : "M" }
{ "_id" : 1, "item" : "ABC", "sizes" : "L" }
{ "_id" : 3, "item" : "IJK", "sizes" : "M" }
<b>Notice the result set does not have documents that did not have sizes, had an empty sizes array or the value of sizes was null</b>
Query3: db.stocks.aggregate( [ { $unwind: { path: "$sizes" } } ] )
{ "_id" : 1, "item" : "ABC", "sizes" : "S" }
{ "_id" : 1, "item" : "ABC", "sizes" : "M" }
{ "_id" : 1, "item" : "ABC", "sizes" : "L" }
{ "_id" : 3, "item" : "IJK", "sizes" : "M" }

Query4: db.stocks.aggregate([{$unwind:{path:"$sizes", includeArrayIndex:"arrayIndex"}}])
{ "_id" : 1, "item" : "ABC", "sizes" : "S", "arrayIndex" : NumberLong(0) }
{ "_id" : 1, "item" : "ABC", "sizes" : "M", "arrayIndex" : NumberLong(1) }
{ "_id" : 1, "item" : "ABC", "sizes" : "L", "arrayIndex" : NumberLong(2) }
{ "_id" : 3, "item" : "IJK", "sizes" : "M", "arrayIndex" : null }

Query5: db.stocks.aggregate( [    { $unwind: { path: "$sizes", preserveNullAndEmptyArrays: true } } ] )
{ "_id" : 1, "item" : "ABC", "sizes" : "S" }
{ "_id" : 1, "item" : "ABC", "sizes" : "M" }
{ "_id" : 1, "item" : "ABC", "sizes" : "L" }
{ "_id" : 2, "item" : "EFG" }
{ "_id" : 3, "item" : "IJK", "sizes" : "M" }
{ "_id" : 4, "item" : "LMN" }
{ "_id" : 5, "item" : "XYZ", "sizes" : null }
<b>The path param is only required if we are using "preserveNullAndEmptyArrays" or "includeArrayIndex"</b>
Query6: db.stocks.aggregate( [ {$sort:{sizes:1}},{ $unwind: "$sizes" } ] )
{ "_id" : 3, "item" : "IJK", "sizes" : "M" }
{ "_id" : 1, "item" : "ABC", "sizes" : "S" }
{ "_id" : 1, "item" : "ABC", "sizes" : "M" }
{ "_id" : 1, "item" : "ABC", "sizes" : "L" }

Query7: db.stocks.aggregate( [ { $unwind: "$sizes" },{$sort:{sizes:1}} ] )
{ "_id" : 1, "item" : "ABC", "sizes" : "L" }
{ "_id" : 1, "item" : "ABC", "sizes" : "M" }
{ "_id" : 3, "item" : "IJK", "sizes" : "M" }
{ "_id" : 1, "item" : "ABC", "sizes" : "S" }
<b>Notice the output of two sorts are different, 1st one sorts and then unwinds. The 2nd one unwinds and then sorts.</b>
</pre>
<b>
- **$out** - this is a destructive operation, if the out collection already existed, this command will destroy it and override it.
- The $out operation creates a new collection in the current database if one does not already exist. The collection is not visible until the aggregation completes. If the aggregation fails, MongoDB does not create the collection.
- If the collection specified by the $out operation already exists, then upon completion of the aggregation, the $out stage atomically replaces the existing collection with the new results collection. The $out operation does not change any indexes that existed on the previous collection. If the aggregation fails, the $out operation makes no changes to the pre-existing collection.
- The pipeline will fail to complete if the documents produced by the pipeline would violate any unique indexes, including the index on the _id field of the original output collection.

<pre>
Query1: db.stocks.aggregate( [ { $unwind: "$sizes" },{$sort:{sizes:1}},{$out:"temp1"} ] ) - will cause a duplicate key.
Query2: db.articles.aggregate({$project:{_id:0}},{$sort:{views:-1}},{$skip:2},{$limit:6},{$out:"temp1"})
Query3: db.temp1.find()
{ "_id" : ObjectId("590bbbe01732a4be2ddfc12e"), "author" : "ty", "score" : 95, "views" : 1000 }
{ "_id" : ObjectId("590bbbe01732a4be2ddfc12f"), "author" : "li", "score" : 94, "views" : 999 }
{ "_id" : ObjectId("590bbbe01732a4be2ddfc130"), "author" : "dave", "score" : 85, "views" : 521 }
{ "_id" : ObjectId("590bbbe01732a4be2ddfc131"), "author" : "dave", "score" : 80, "views" : 100 }
{ "_id" : ObjectId("590bbbe01732a4be2ddfc132"), "author" : "annT", "score" : 60, "views" : 50 }
Query4: db.articles.aggregate({$sort:{views:-1}},{$skip:2},{$limit:6},{$out:"temp1"})
Query5: db.temp1.find()
{ "_id" : ObjectId("55f5a1d3d4bede9ac365b25b"), "author" : "ty", "score" : 95, "views" : 1000 }
{ "_id" : ObjectId("55f5a1d3d4bede9ac365b25a"), "author" : "li", "score" : 94, "views" : 999 }
{ "_id" : ObjectId("512bc962e835e68f199c8687"), "author" : "dave", "score" : 85, "views" : 521 }
{ "_id" : ObjectId("512bc95fe835e68f199c8686"), "author" : "dave", "score" : 80, "views" : 100 }
{ "_id" : ObjectId("55f5a1d3d4bede9ac365b259"), "author" : "annT", "score" : 60, "views" : 50 }

</pre>
<i>
<li>Notice Query 3 and 5, the Object ID in case of 3 will be generated by MongoDB, however in 5 they are copied from the original table. Make sure the _ids are unique. Notice further that the collection has been overridden</li>
</i>

- **$group**
- The _id field is mandatory; however, you can specify an _id value of null to calculate accumulated values for all the input documents as a whole.


- The <accumulator> operator must be one of the following accumulator operators:

          * $sum - Returns a sum of numerical values. Ignores non-numeric values.
          * $avg - Returns an average of numerical values. Ignores non-numeric values.
          * $first - Returns a value from the first document for each group. Order is only defined if the documents are in a defined order.
          * $last - Returns a value from the last document for each group. Order is only defined if the documents are in a defined order.
          * $max - Returns the highest expression value for each group.
          * $min - Returns the lowest expression value for each group.
          * $push - Returns an array of expression values for each group.
          * $addToSet - Returns an array of unique expression values for each group. Order of the array elements is undefined.
          * $stdDevPop - Returns the population standard deviation of the input values.
          * $stdDevSamp- Returns the sample standard deviation of the input values.

<pre>
{ $group: { _id: <expression>, <field1>: { <accumulator1> : <expression1> }, ... } }

Query1: db.sales.find()
{ "_id" : 1, "item" : "abc", "price" : 10, "quantity" : 2, "date" : ISODate("2014-03-01T08:00:00Z") }
{ "_id" : 2, "item" : "jkl", "price" : 20, "quantity" : 1, "date" : ISODate("2014-03-01T09:00:00Z") }
{ "_id" : 3, "item" : "xyz", "price" : 5, "quantity" : 10, "date" : ISODate("2014-03-15T09:00:00Z") }
{ "_id" : 4, "item" : "xyz", "price" : 5, "quantity" : 20, "date" : ISODate("2014-04-04T11:21:39.736Z") }
{ "_id" : 5, "item" : "abc", "price" : 10, "quantity" : 10, "date" : ISODate("2014-04-04T21:23:13.331Z") }

Query2: db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           count: { $sum: 1 }
        }
      }
   ]
)
{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "count" : 2 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "count" : 1 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "count" : 2 }

Query3 :db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           count: { $sum: 2 }
        }
      }
   ]
)

{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "count" : 4 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "count" : 2 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "count" : 4 }

Query4 :db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           count: { $sum: 3 }
        }
      }
   ]
)
{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "count" : 6 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "count" : 3 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "count" : 6 }

Query5: db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           averageQuantity: { $avg: "$quantity" },
        }
      }
   ]
)
{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "averageQuantity" : 15 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "averageQuantity" : 10 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "averageQuantity" : 1.5 }

Query6: db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           totalPrice: { $sum: "$price"}
        }
      }
   ]
)
{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "totalPrice" : 15 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "totalPrice" : 5 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "totalPrice" : 30 }

Query7: db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           totalPrice: { $sum: "$quantity"}
        }
      }
   ]
)
{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "totalPrice" : 30 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "totalPrice" : 10 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "totalPrice" : 3 }
Query8: db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           totalPrice: { $sum: { $multiply: [ "$price", "$quantity" ] } },
        }
      }
   ]
)
{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "totalPrice" : 200 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "totalPrice" : 50 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "totalPrice" : 40 }
Query9: db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           totalPrice: { $sum: { $multiply: [ "$price", "$quantity" ] } },
           averageQuantity: { $avg: "$quantity" },
           count: { $sum: 1 }
        }
      }
   ]
)

{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "totalPrice" : 200, "averageQuantity" : 15, "count" : 2 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "totalPrice" : 50, "averageQuantity" : 10, "count" : 1 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "totalPrice" : 40, "averageQuantity" : 1.5, "count" : 2 }

Query10: db.sales.aggregate(
   [
      {
        $group : {
           _id : { month: { $month: "$date" }, day: { $dayOfMonth: "$date" }, year: { $year: "$date" } },
           totalPrice: { $sum: { $multiply: [ "$price", "$quantity" ] } },
           averageQuantity: { $avg: "$quantity" },
           count: { $sum: 2 }
        }
      }
   ]
)
{ "_id" : { "month" : 4, "day" : 4, "year" : 2014 }, "totalPrice" : 200, "averageQuantity" : 15, "count" : 4 }
{ "_id" : { "month" : 3, "day" : 15, "year" : 2014 }, "totalPrice" : 50, "averageQuantity" : 10, "count" : 2 }
{ "_id" : { "month" : 3, "day" : 1, "year" : 2014 }, "totalPrice" : 40, "averageQuantity" : 1.5, "count" : 4 }

Query11: db.sales.aggregate(
   [
      {
        $group : {
           _id : null,
           totalPrice: { $sum: { $multiply: [ "$price", "$quantity" ] } },
           averageQuantity: { $avg: "$quantity" },
           count: { $sum: 1 }
        }
      }
   ]
)
{ "_id" : null, "totalPrice" : 290, "averageQuantity" : 8.6, "count" : 5 }

<b> Finding distinct values</b>
Query12: db.sales.aggregate( [ { $group : { _id : "$item" } } ] ) 
{ "_id" : "xyz" }
{ "_id" : "jkl" }
{ "_id" : "abc" }

Query13: db.books.find()
{ "_id" : 8751, "title" : "The Banquet", "author" : "Dante", "copies" : 2 }
{ "_id" : 8752, "title" : "Divine Comedy", "author" : "Dante", "copies" : 1 }
{ "_id" : 8645, "title" : "Eclogues", "author" : "Dante", "copies" : 2 }
{ "_id" : 7000, "title" : "The Odyssey", "author" : "Homer", "copies" : 10 }
{ "_id" : 7020, "title" : "Iliad", "author" : "Homer", "copies" : 10 }

Query14: db.books.aggregate(
   [
     { $group : { _id : "$author", books: { $push: "$title" } } }
   ]
)
{ "_id" : "Homer", "books" : [ "The Odyssey", "Iliad" ] }
{ "_id" : "Dante", "books" : [ "The Banquet", "Divine Comedy", "Eclogues" ] }

<i>The following aggregation operation uses the $$ROOT system variable to group the documents by authors. </i>
Query15: db.books.aggregate(
   [
     { $group : { _id : "$author", books: { $push: "$$ROOT" } } }
   ]
)
{
  "_id" : "Homer",
  "books" :
     [
       { "_id" : 7000, "title" : "The Odyssey", "author" : "Homer", "copies" : 10 },
       { "_id" : 7020, "title" : "Iliad", "author" : "Homer", "copies" : 10 }
     ]
}

{
  "_id" : "Dante",
  "books" :
     [
       { "_id" : 8751, "title" : "The Banquet", "author" : "Dante", "copies" : 2 },
       { "_id" : 8752, "title" : "Divine Comedy", "author" : "Dante", "copies" : 1 },
       { "_id" : 8645, "title" : "Eclogues", "author" : "Dante", "copies" : 2 }
     ]
}
</pre>
<i>
<li>Query2,3 and 4, as the count in $sum increases, the output is multiplied by that number</li>
</i>

**More Examples**
<pre>
<b>Important:: Double Grouping(Video)</b> 

[Double Grouping](https://university.mongodb.com/videos/y/EIWF9Oxeb8M)

use agg
db.products.aggregate(
   [
     { $group : { _id : "$category", count: { $sum: 1 } } }
   ]
)
db.products.aggregate(
   [
     { $group : { _id : "$manufacturer", count: { $sum: 1 } } }
   ]
)
<b><i>Group by multiple fields</i></b>
db.products.aggregate(
   [
     { $group : { _id : {manufacturer:"$manufacturer", category:"$category"}, count: { $sum: 1 } } }
   ]
)

<b><i>Changing the labels of _id</i></b>
db.products.aggregate(
   [
     { $group : { _id : {maker:"$manufacturer", laptop:"$category"}, count: { $sum: 1 } } }
   ]
)

<b><i>group with sum, avg, max, min</i></b>
db.products.aggregate(    
     [      
        { $group : { _id : {maker:"$manufacturer", laptop:"$category"}, count: { $sum: "$price" } } }    
    ] 
)

db.zips.aggregate(    
     [      
        { $group : { _id : {maker:"$state"}, count: { $sum: "$pop" } } }    
    ] 
)

db.products.aggregate(    
     [      
        { $group : { _id : {maker:"$manufacturer", laptop:"$category"}, count: { $avg: "$price" } } }    
    ] 
)

db.zips.aggregate(    
     [      
        { $group : { _id : {state:"$state"}, count: { $avg: "$pop" } } }    
    ] 
)
db.products.aggregate(    
     [      
        { $group : { _id : {maker:"$manufacturer", laptop:"$category"}, count: { $max: "$price" } } }    
    ] 
)
db.zips.aggregate([{"$group":{"_id":"$state", "pop":{"$max":"$pop"}}}])

db.products.aggregate(    
     [      
        { $group : { _id : {maker:"$manufacturer", laptop:"$category"}, count: { $min: "$price" } } }    
    ] 
)
db.zips.aggregate([{"$group":{"_id":"$state", "pop":{"$min":"$pop"}}}])
<b><i>group with first and last, they require that the document should be sorted before they are used it only makes sense then, else they give arbitrary results</i></b>
db.zips.aggregate([
    /* get the population of every city in every state */
    {$group:
     {
	 _id: {state:"$state", city:"$city"},
	 population: {$sum:"$pop"},
     }
    },
     /* sort by state, population */
    {$sort: 
     {"_id.state":1, "population":-1}
    },
    /* group by state, get the first item in each group */
    {$group: 
     {
	 _id:"$_id.state",
	 city: {$first: "$_id.city"},
	 population: {$first:"$population"}
     }
    }
])

<b><i>group with addToSet and push</i></b>
db.products.aggregate(
   [
     { $group : { _id : {maker:"$manufacturer"}, categories: { $addToSet: "$category" } } }
   ]
)

[The category is added to the set only if its not already added to the set]
db.products.aggregate(    [      { $group : { _id : {maker:"$manufacturer"}, categories: { $push: "$category" } } }    ] )

[Push is very similar to addToSet, the only difference is that it allows duplicates. it grows very first. ]

<b><i>$project</i></b> [ The project may not necessarily retain the order given in the $project stage ] 
db.products.aggregate([
    {$project:
     {
	 _id:0,
	 'maker': {$toLower:"$manufacturer"},
	 'details': {'category': "$category",
		     'price' : {"$multiply":["$price",10]}
		    },
	 'item':'$name'
     }
    }
])

db.zips.aggregate([
    {$project:
     {
     "_id":0,
	 "city": {$toLower:"$city"},
	 "pop": "$pop",
	 "state": "$state",
	 "zip":"$_id"
     }
    }
])

db.zips.aggregate([
    {$project:
     {
     "_id":0,
	 "city": {$toLower:"$city"},
	 "pop": 1,
	 "state": 1,
	 "zip":"$_id"
     }
    }
])
[last 2 queries will have the same result]
<b><i>$match</i></b>
db.zips.aggregate([
    {$match:
     {
	 "state": "CA"
     }
    }
])




db.zips.aggregate([
    {$match:
     {
	 state:"CA"
     }
    },
    {$group:
     {
	 _id: "$city",
	 population: {$sum:"$pop"},
	 zip_codes: {$addToSet: "$_id"}
     }
    }
])


db.zips.aggregate([
    {$match:
     {
	 state:"CA"
     }
    },
    {$group:
     {
	 _id: "$city",
	 population: {$sum:"$pop"},
	 zip_codes: {$addToSet: "$_id"}
     }
    },
    {$project:
     {
	 _id: 0,
	 city: "$_id",
	 population: 1,
	 zip_codes:1
     }
    }
     
])
[The project in the last query might not have retained the order in which the fields are output on console.]

<b><i>$sort</i></b>
db.zips.aggregate([
    {$match:
     {
	 state:"CA"
     }
    },
    {$group:
     {
	 _id: "$city",
	 population: {$sum:"$pop"},
	 zip_codes: {$addToSet: "$_id"}
     }
    },
    {$project:
     {
	 _id: 0,
	 city: "$_id",
	 population: 1,
     }
    },
    {$sort:
     {
	 population:-1
     }
    }   
])

db.zips.aggregate([
{$sort:
     {
	 state:1,
	 city:1,
     }
}
])
<b><i>$limit and $skip</i></b> [you should always sort and then use skip or limit, otherwise it doesnt make much sense, also 1st skip and then limit, as it makes more sense]

db.zips.aggregate([
    {$match:
     {
	 state:"CA"
     }
    },
    {$group:
     {
	 _id: "$city",
	 population: {$sum:"$pop"},
	 zip_codes: {$addToSet: "$_id"}
     }
    },
    {$project:
     {
	 _id: 0,
	 city: "$_id",
	 population: 1,
     }
    },
    {$sort:
     {
	 population:-1
     }
    } ,
    {$skip: 10},
    {$limit: 5}  
])


db.zips.aggregate([
    {$match:
     {
	 state:"CA"
     }
    },
    {$group:
     {
	 _id: "$city",
	 population: {$sum:"$pop"},
	 zip_codes: {$addToSet: "$_id"}
     }
    },
    {$project:
     {
	 _id: 0,
	 city: "$_id",
	 population: 1,
     }
    },
    {$sort:
     {
	 population:-1
     }
    } ,
    {$limit: 5}  ,
    {$skip: 10}
])

[the output of the last query would be 0 documents since limit will restrict the o/p to 5 documents and then skip will skip 10 documents]

<b><i>$unwind</i></b> [$push is opposite of $unwind]
Check Video 
</pre>