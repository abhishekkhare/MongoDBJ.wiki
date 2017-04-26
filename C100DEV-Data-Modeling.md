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



