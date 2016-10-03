### Key Points: ###
+ If the collection does not currently exist, insert operations will create the collection.
+ Every document stored in a collection require a unique _id field that acts as a primary key.
+ If the _id field is unspecified in the documents, MongoDB uses ObjectIds as the default value for the _id field.
+ ObjectIds are small, likely unique, fast to generate, and ordered. ObjectId values consists of 12-bytes, where the first four bytes are a timestamp that reflect the ObjectId’s creation, specifically:
   * a 4-byte value representing the seconds since the Unix epoch,
   * a 3-byte machine identifier,
   * a 2-byte process id, and
   * a 3-byte counter, starting with a random value.

+ When a single write operation modifies multiple documents, the modification of each document is atomic, but the operation as a whole is not atomic and other operations may interleave. 
+ In MongoDB, documents stored in a collection require a unique _id field that acts as a primary key. If the _id field is unspecified in the documents, MongoDB uses ObjectIds as the default value for the _id field.
+ All write operations in MongoDB are atomic on the level of a single document.

**Insert Methods**
   * db.collection.insertOne() - inserts a single document into a collection.
   * db.collection.insertMany() - inserts multiple documents into a collection.
   * db.collection.insert() - inserts a single document or multiple documents into a collection. To insert a single document, pass a document to the method; to insert multiple documents, pass an array of documents to the method.