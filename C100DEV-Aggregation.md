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

- **$match
