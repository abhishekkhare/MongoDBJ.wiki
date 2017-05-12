### Notes

One to One - Single Document [Employee - Resume]

One to Many -  Multiple document [City - People]

One to Few -  Single Document [Bolg Post - Comment] use linking with Arrays

Many to Many - Single or Multiple depending on the access pattern and performance [Student -  Teacher]


Benefit of Embedding:
- Improve Read performance.
- One Round trip to the Database.
<br><br><br><br>

<b><i> Others </b></i>
- [Tree Video](https://university.mongodb.com/videos/y/lIjXyQklGWY)
- [GRIDFS](https://university.mongodb.com/videos/y/AsL5p1Z0Ss8)
- [Read only views](https://university.mongodb.com/videos/y/cNODD1GhYTY)
- [Creating read only views](https://university.mongodb.com/videos/y/YeijJRjq_zA)
- [Efficiency of querying read only views ](https://university.mongodb.com/videos/y/knTIfr-4Z-g)
- [Decimal Support Demo](https://university.mongodb.com/videos/y/RBfkvfLRPbo)
*********************************************************************************************************
### Understand the overriding principles of data modeling
### Given two alternative data models, can determine which will be more efficient
### Know common patterns for schema design
### Know the benefits of special data formats in MongoDB
### Understand the implications of the storage engine for data modeling



### Introduction
- Fundamental data modeling considerations such as consideration for common data access patterns
- How we define the term "working set"
- Why considerations of the working set and working set size are important for efficient read and write operations
- Features used to model data in various ways, including:
          * GridFS
          * Read-only views
          * Collations

- [Data Modeling Introduction](https://docs.mongodb.com/master/core/data-modeling-introduction)

### Document Structure

- The difference between embedding documents and creating references
- What it means to denormalize data
- How each of these practices are used to model data in a collection

- Embedding data - it improves read performance and allows a single trip to DB to get all the information. The only downside is that if the document moves a lot on the disc, because of increasing size, in this case embedding more information in a single document might not be good.
- [Data Model Design](https://docs.mongodb.com/v3.0/core/data-model-design)

### One-to-One Relationships
- How to model one-to-one relationships
- Advantages and disadvantages of embedding vs. referencing for one-to-one relationships

- Decision to embed or reference would depend on - Frequency of access, size of item and Atomicity of data.
- [Model One-to-One Relationships with Embedded Documents](https://docs.mongodb.com/master/tutorial/model-embedded-one-to-one-relationships-between-documents)

### One-to-Many Relationships
- Your options for modeling one-to-many relationships
- Advantages and disadvantages of each options
- Common patterns for modeling one-to-many relationships
- [Model One-to-Many Relationships with Embedded Documents](https://docs.mongodb.com/master/tutorial/model-embedded-one-to-many-relationships-between-documents)

### Many-to-Many Relationships
- How to model many-to-many relationships
  
### Modeling Tree Structures
- Common tree structure modeling patterns
- Advantages & disadvantages of each for reading & writing
- [Model Tree Structures](https://docs.mongodb.com/master/applications/data-models-tree-structures)
- [Model Tree Structures with Parent References](https://docs.mongodb.com/master/tutorial/model-tree-structures-with-parent-references)
- [Model Tree Structures with Child References](https://docs.mongodb.com/master/tutorial/model-tree-structures-with-child-references)
- [Model Tree Structures with an Array of Ancestors](https://docs.mongodb.com/master/tutorial/model-tree-structures-with-ancestors-array)
- [Model Tree Structures with Materialized Paths](https://docs.mongodb.com/master/tutorial/model-tree-structures-with-materialized-paths)
- [Model Tree Structures with Nested Sets](https://docs.mongodb.com/master/tutorial/model-tree-structures-with-nested-sets)

### Schema Design Patterns
- How to model data for keyword search [Model Data to Support Keyword Search](https://docs.mongodb.com/master/tutorial/model-data-for-keyword-search)
- How to model monetary data[Model Monetary Data](https://docs.mongodb.com/master/tutorial/model-monetary-data)

### MongoDB BLOB Options
- That GridFS can store large binary files in a queryable format
- Approximately how large the documents in GridFS are
- How to store data in GridFS
- [GridFS](https://docs.mongodb.com/manual/core/gridfs)

### Views
- What a view does
- How a view uses indexes
- How to create a view
- What you can build a view on

- We cannot write to a view, if we try we will get an error.
- you cannot rename a view, its immutable.
- Some of the things that you can't do with a veiw:
            * MapReduce
            * $Text queries
            * Handful of Projections Operators like $(positional dollar),$slice,$elematch and $meta.
- Views are Readonly, they do not actually contain any document.
- If you write to the source collection, the view will show the changes to the collection.
- No space is used by the views, except for a new document in the system.views collection, which contains the view definition.
-  Uses of a view.
            * Security: you can restrict who sees what, by limiting the data(fields) from the source collection into the view.
            * Simplify: if you plan to use a query quite frequently, you can define it as a view.
- We can drop a view by using the db.viewname.drop() command, it simply removes the corresponding document from the system.views collection.
- If the source collection is dropped , the view would still exist, it would simply consider the source collection to be empty. If the source collection is repopulated, the view will reflect that.
- An index can't be created directly on a view.
- We can use explain() to find what the view does.
- The source of a view can be another view.
<pre>
db.createView(<view>, <source>, <pipeline>, <collation> )
Query1:
db.surveys.find().pretty()
{
	"_id" : 1,
	"empNumber" : "abc123",
	"feedback" : {
		"management" : 3,
		"environment" : 3
	},
	"department" : "A"
}
{
	"_id" : 2,
	"empNumber" : "xyz987",
	"feedback" : {
		"management" : 2,
		"environment" : 3
	},
	"department" : "B"
}
{
	"_id" : 3,
	"empNumber" : "ijk555",
	"feedback" : {
		"management" : 3,
		"environment" : 4
	},
	"department" : "A"
}

Query2: db.createView("managementFeedback","surveys",[{$project:{"management":"$feedback.management",department:1}}])

Query3: db.managementFeedback.find()
{ "_id" : 1, "department" : "A", "management" : 3 }
{ "_id" : 2, "department" : "B", "management" : 2 }
{ "_id" : 3, "department" : "A", "management" : 3 }

Query4: db.system.views.find()
{ "_id" : "C100DEV.managementFeedback", "viewOn" : "surveys", "pipeline" : [ { "$project" : { "management" : "$feedback.management", "department" : 1 } } ] }

Query5: db.managementFeedback.aggregate([ { $sortByCount: "$department" } ] )
{ "_id" : "A", "count" : 2 }
{ "_id" : "B", "count" : 1 }

</pre>


### Collations and Case Insensitive Indexes

### The NumberDecimal Type
