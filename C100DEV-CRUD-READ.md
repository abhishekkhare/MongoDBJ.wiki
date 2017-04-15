### Correctly use the query, projection, and options parameters
### Sort query results
### Demonstrate an understanding of all match and projection operators
### Read and interpret regular expressions as used in MongoDB queries
### Demonstrate an understanding of how find() queries work with arrays

1 **db.collection.find()** - Selects documents in a collection and returns a cursor to the selected documents.

- **query** - document - Optional. Specifies selection filter using query operators. To return all documents in a collection, omit this parameter or pass an empty document ({}).
- **projection** - document - Optional. Specifies the fields to return in the documents that match the query filter. To return all fields in the matching documents, omit this parameter. For details, see Projection.
- **Returns:**	A cursor to the documents that match the query criteria. When the find() method “returns documents,” the method is actually returning a cursor to the documents.

- db.bios.find() - Find All Documents in a Collection
- db.products.find( { qty: { $gt: 25 } } ) - Returns a cursor for all documents that have qty greater than 25.
- db.bios.find( { _id: 5 } ) - Returns cursor to the document that _id value as 5.
- <pre>db.bios.find(
   {
      _id: { $in: [ 5,  ObjectId("507c35dd8fada716c89d0013") ] }
   })
</pre> - Returns a cursor to documents that have _id as 5 or 507c35dd8fada716c89d0013.
- db.students.find( { score: { $gt: 0, $lt: 2 } } ) - Returns a cursor for students who have score greater than 0 but less than 2.








- **Some Examples**
<i>Examples of Scalar queries with one or multiple query arguments. Notice that the multiple arguments are implicitly AND</i>
<pre>
db.movieDetails.find().count()
2295
db.movieDetails.find({"rated" : "PG"}).count()
108
db.movieDetails.find({"rated" : "PG",year:2009}).count()
5
</pre>

<i>Examples of  queries on embedded documents . Here we use the dot notation to identify a field inside an embedded document. Note the key "tomato.meter" for dot notation must be enclosed in quotes</i>
<pre>
db.movieDetails.find({"tomato.meter":100}).count()
8
</pre>

<i>Examples of  queries with Array inside a document. The Array queries can be of following types:
- On the entire Array, In this kind of query the order of Array elements matters. It also matters that all elements of the Array are listed in the query.</i>
<pre> db.movieDetails.find({writers:["James Fogle","Gus Van Sant","Daniel Yost"]}).count()
1
db.movieDetails.find({writers:["James Fogle","Daniel Yost","Gus Van Sant"]}).count()
0
db.movieDetails.find({writers:["James Fogle","Gus Van Sant"]}).count()
0
</pre>
- <i>Based on Any element. Here we try to find all documents with one of the Array(Actors) value that matches the query criteria(Jeff Bridges). Note that an Array filed can be searched with scalar value, not necessary to give an array document as query unless we want to match the entire document.</i>
<pre>
db.movieDetails.find({actors:"Jeff Bridges"}).count()
4
</pre>

- <i>Based on a Specific element. If we want to identify documents, where an element occurs at a particular location with the Array. Notice since we are using the dot operator the key should be within quotes. The example below shows that "Jeff Bridges" exists as actor in 4 documents. But as the 1st element of the Array only in 2 documents</i>
<pre>
db.movieDetails.find({"actors":"Jeff Bridges"}).count()
4
db.movieDetails.find({"actors.0":"Jeff Bridges"}).count()
2
</pre>
