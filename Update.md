* Update Methods:
       * db.collection.**updateOne()** - Updates at most a single document that match a specified filter even though multiple documents may match the specified filter.
       * db.collection.**updateMany()** - Update all documents that match a specified filter.
       * db.collection.**replaceOne()** - Replaces at most a single document that match a specified filter even though multiple documents may match the specified filter.The replacement document can have different fields from the original document. In the replacement document, you can omit the _id field since the _id field is immutable; however, if you do include the _id field, it must have the same value as the current value.
       * db.collection.**update()** - Either updates or replaces a single document that match a specified filter or updates all documents that match a specified filter.
* Once set, you cannot update the value of the _id field nor can you replace an existing document with a replacement document that has a different _id field value.
* When performing update operations that increase the document size beyond the allocated space for that document, the update operation relocates the document on disk.
* If the update method includes **{upsert:true}** and no documents match the specified filter, then the operation creates a new document and inserts it. If there are matching documents, then the operation modifies or replaces the matching document or documents.
* Update Syntax: `{<update operator>: { <field1>: <value1>, ... },<update operator>: { <field2>: <value2>, ... }, ...}`
       * `db.users2.updateOne({"favorites.artist":"Picasso"},{$set:{"favorites.food":"pie1",type:4}})` - the filter matches two documents, however only one of them is modified.
       * `db.users2.updateMany({"favorites.artist":"Picasso"},{$set:{"favorites.artist":"Pisanello",type:3}})`  - the filter matches two documents and both the documents are modified.
       * `db.users2.update({"favorites.artist":"Pisanello"},{$set:{"favorites.food":"pizza",type:0}})` - the filter matches two documents, however only one of them is modified.
       * `db.users2.update({"favorites.artist":"Pisanello"},{$set:{"favorites.food":"Jaleebi",type:1}},{multi:true})` -- the filter matches two documents and both the documents are modified, since we have configured **multi:true**
       * `db.users2.replaceOne({name:"abc"},{name:"amy",age:34,type:2,status:"P",favorites:{"artist":"M.F.H",food:"Paani Poori"}})` - this will replace the document, with the new document having just this data. Check what happens when you run update for similar query `db.users2.update({name:"xyz"},{name:"amy",age:34,type:2,status:"P",favorites:{"artist":"M.F.H",food:"Paani Poori"}})`. It does the same job.




