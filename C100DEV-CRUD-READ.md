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
- 

