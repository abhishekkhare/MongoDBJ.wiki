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

Examples: 

doc = {"name":"abhi","age":37,"profession":"SE"}

{ "name" : "abhi", "age" : 37, "profession" : "SE" }

db.people.insert(doc)

==>WriteResult({ "nInserted" : 1 })

db.people.find()

==>{ "_id" : ObjectId("58e69612ffa388d005e98826"), "name" : "abhi", "age" : 37, "profession" : "SE" }

-------------------------------------------------------------------------------------------------------------------------
db.products.insert( {item: "card", qty: 15 } )

==>{"_id" : ObjectId("5063114bd386d8fadbd6b004"), "item" : "card", "qty" : 15 }db.products.insert({"_id": 10, item: "box", qty: 20 })
-------------------------------------------------------------------------------------------------------------------------
db.products.insert(
   [
     {_id: 11, item: "pencil", qty: 50, type: "no.2" },
     { item: "pen", qty: 20 },
     { item: "eraser", qty: 25 }
   ]
)


==>{"_id" : 11, "item" : "pencil", "qty" : 50, "type" : "no.2" }

{ "_id" : ObjectId("51e0373c6f35bd826f47e9a0"), "item" : "pen", "qty" : 20 }

{ "_id" : ObjectId("51e0373c6f35bd826f47e9a1"), "item" : "eraser", "qty" : 25 }

-------------------------------------------------------------------------------------------------------------------------
2.**db.collection.insertOne(<JSON Document>)** - inserts a single document into a collection.
`db.inventory.insertOne(
   { item: "canvas", qty: 100, tags: ["cotton"], size: { h: 28, w: 35.5, uom: "cm" } }
)`

