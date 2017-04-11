### Properly use the insert, save, update, and findAndModify commands to create new documents
### Match insert commands with descriptions of what they do
### Know how to perform bulk inserts
### Understand the uniqueness constraint of _id fields and its implications for CRUD operations
### Understand how ObjectIds are created and used in MongoDB

1. **db.collection.insert()** -  db.collection.insert(<JSON document(s)>)

`db.collection.insert(
   <document or array of documents>,
   {
     writeConcern: <document>,
     ordered: <boolean>
   }
)`

- **document** - document or array - A document or array of documents to insert into the collection.
- **writeConcern** - document - Optional. A document expressing the write concern. Omit to use the default write concern. 
- **ordered** - boolean - Optional. If true, perform an ordered insert of the documents in the array, and if an error occurs with one of documents, MongoDB will return without processing the remaining documents in the array. If false, perform an unordered insert, and if an error occurs with one of documents, continue processing the remaining documents in the array. Defaults to true.
- **Returns:**	
    * A WriteResult object for single inserts.
    * A BulkWriteResult object for bulk inserts.

<pre>doc = {"name":"abhi","age":37,"profession":"SE"}
{ "name" : "abhi", "age" : 37, "profession" : "SE" }
db.people.insert(doc)
==>WriteResult({ "nInserted" : 1 })
db.people.find()
==>{ "_id" : ObjectId("58e69612ffa388d005e98826"), "name" : "abhi", "age" : 37, "profession" : "SE" }</pre>
-------------------------------------------------------------------------------------------------------------------------
<pre>db.products.insert( {item: "card", qty: 15 } )
==>{"_id" : ObjectId("5063114bd386d8fadbd6b004"), "item" : "card", "qty" : 15 }
db.products.insert({"_id": 10, item: "box", qty: 20 })
==>{"_id" : 10, "item" : "box", "qty" : 20 }</pre>
-------------------------------------------------------------------------------------------------------------------------
<pre>
db.products.insert(
   [
     {_id: 11, item: "pencil", qty: 50, type: "no.2" },
     { item: "pen", qty: 20 },
     { item: "eraser", qty: 25 }
   ]
)
==>{"_id" : 11, "item" : "pencil", "qty" : 50, "type" : "no.2" }
{ "_id" : ObjectId("51e0373c6f35bd826f47e9a0"), "item" : "pen", "qty" : 20 }
{ "_id" : ObjectId("51e0373c6f35bd826f47e9a1"), "item" : "eraser", "qty" : 25 }</pre>
-------------------------------------------------------------------------------------------------------------------------
2.**db.collection.insertOne(<JSON Document>)** - inserts a single document into a collection.

<pre>db.inventory.insertOne({ item: "canvas", qty: 100, tags: ["cotton"], size: { h: 28, w: 35.5, uom: "cm"}})</pre>

3.**db.collection.insertMany()** can insert multiple documents into a collection. Pass an array of documents to the method.
<pre>
db.inventory.insertMany([
   { item: "journal", qty: 25, tags: ["blank", "red"], size: { h: 14, w: 21, uom: "cm" } },
   { item: "mat", qty: 85, tags: ["gray"], size: { h: 27.9, w: 35.5, uom: "cm" } },
   { item: "mousepad", qty: 25, tags: ["gel", "blue"], size: { h: 19, w: 22.85, uom: "cm" } }
])
</pre>
<i>If the collection does not currently exist, insert operations will create the collection.In MongoDB, each document stored in a collection requires a unique _id field that acts as a primary key. If an inserted document omits the _id field, the MongoDB driver automatically generates an ObjectId for the _id field.All write operations in MongoDB are atomic on the level of a single document.<i>

4.**db.collection.save()** - will cause a document to be inserted if the _id is not included, or the _id doesn't match any documents.
<pre>db.collection.save(
   <document>,
   {
     writeConcern: <document>
   }
)</pre> 

- **document** - document - A document to save to the collection.
- **writeConcern** - document - Optional. A document expressing the write concern. Omit to use the default write concern.
- **Returns** - A WriteResult object that contains the status of the operation.

<pre>
db.products.save( { item: "book", qty: 40 } )
WriteResult({ "nInserted" : 1 })
db.products.find()
{ "_id" : ObjectId("58e6aa60ffa388d005e9882b"), "item" : "book", "qty" : 40 }
</pre>
<i>See the difference between the two writeResults, in case of the 1st one, since no records were present. It talks about only write in case of 2nd since record was present, it talks about modified/inserted. </i>
<pre>
db.products.save( { _id: 100, item: "water", qty: 30 } )
WriteResult({ "nMatched" : 0, "nUpserted" : 1, "nModified" : 0, "_id" : 100 })
db.products.find()
{ "_id" : ObjectId("58e6aa60ffa388d005e9882b"), "item" : "book", "qty" : 40 }
{ "_id" : 100, "item" : "water", "qty" : 30 }
</pre>
<pre>
db.products.save( { _id : 100, item : "juice" } )
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
{ "_id" : ObjectId("58e6aa60ffa388d005e9882b"), "item" : "book", "qty" : 40 }
{ "_id" : 100, "item" : "juice" }
</pre>
5. **db.collection.update()** - will insert documents in some circumstances ("upserts").
<pre>
db.collection.update(
   <query>,
   <update>,
   {
     upsert: <boolean>,
     multi: <boolean>,
     writeConcern: <document>,
     collation: <document>
   }
)
</pre>

- **query** - document - The selection criteria for the update. The same query selectors as in the find() method are available. 
<i>When you execute an update() with upsert: true and the query matches no existing document, MongoDB will refuse to insert a new document if the query specifies conditions on the _id field using dot notation.</i>
- **update** - document - The modifications to apply. 
- **upsert** - boolean - Optional. If set to true, creates a new document when no document matches the query criteria. The default value is false, which does not insert a new document when no match is found.
- **multi** - boolean - Optional. If set to true, updates multiple documents that meet the query criteria. If set to false, updates one document. The default value is false.
- **writeConcern** - document - Optional. A document expressing the write concern. Omit to use the default write concern.
- **Returns** - A WriteResult object that contains the status of the operation.

<pre>
db.people.update({ name: "Andy" },{name: "Andy",rating: 1, score: 1},{upsert: true})
WriteResult({"nMatched" : 0,"nUpserted" : 1,"nModified" : 0,"_id" : ObjectId("58e6aec09ba29ad90b9245ce")})
db.people.find()
{ "_id" : ObjectId("58e69612ffa388d005e98826"), "name" : "abhi", "age" : 37, "profession" : "SE" }
{ "_id" : ObjectId("58e6aec09ba29ad90b9245ce"), "name" : "Andy", "rating" : 1, "score" : 1 }
</pre>
[update details](https://docs.mongodb.com/manual/reference/method/db.collection.update/?_ga=1.105939146.818892216.1490746431)

6 **db.collection.findAndModify()** - can result in an insert if updating and "upsert" is set to true
<pre>
db.collection.findAndModify({
    query: <document>,
    sort: <document>,
    remove: <boolean>,
    update: <document>,
    new: <boolean>,
    fields: <document>,
    upsert: <boolean>,
    bypassDocumentValidation: <boolean>,
    writeConcern: <document>,
    collation: <document>
});
</pre>
- **query** - document - Optional. The selection criteria for the modification. The query field employs the same query selectors as used in the db.collection.find() method. Although the query may match multiple documents, findAndModify() will only select one document to modify.
- **sort** - document - Optional. Determines which document the operation modifies if the query selects multiple documents. findAndModify() modifies the first document in the sort order specified by this argument.
- **remove** - boolean - Must specify either the remove or the update field. Removes the document specified in the query field. Set this to true to remove the selected document . The default is false.
- **update** - document - Must specify either the remove or the update field. Performs an update of the selected document. The update field employs the same update operators or field: value specifications to modify the selected document.
- **new** - boolean - Optional. When true, returns the modified document rather than the original. The findAndModify() method ignores the new option for remove operations. The default is false.
- **fields** - document - Optional. A subset of fields to return. The fields document specifies an inclusion of a field with 1, as in: fields: { <field1>: 1, <field2>: 1, ... }. See projection.
- **upsert** - boolean - Optional. Used in conjuction with the update field. When true, findAndModify() either:

    Creates a new document if no documents match the query. For more details see upsert behavior.
    Updates a single document that matches the query.

To avoid multiple upserts, ensure that the query fields are uniquely indexed.Defaults to false.

- **maxTimeMS** - integer - Optional. Specifies a time limit in milliseconds for processing the operation.

**Most questions about document creation will involve the db.collection.insert() command.**
