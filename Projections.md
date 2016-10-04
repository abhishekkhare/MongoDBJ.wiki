+ By default, queries in MongoDB return all fields in matching documents. To limit the amount of data that MongoDB sends to applications, you can include a projection document in the query operation.
+ db.users.find({},{field1: <value>, field2: <value> ...}) - the 1st{} represents the filter criteria and the 2nd represents the projection criteria.
     * The <value> can be any of the following:
          * 1 or true to include the field in the return documents.
          * 0 or false to exclude the field.
          * Expression using a _**Projection Operators**_.
     * **_Note:_** For the _id field, you do not have to explicitly specify _id: 1 to return the _id field. The db.collection.find() method always returns the _id field unless you specify _id: 0 to suppress the field._
     * **_Note:_** A projection cannot contain both include and exclude specifications, except for the exclusion of the _id field. In projections that explicitly include fields, the _id field is the only field that you can explicitly exclude.
+ Sample Document`{
   "_id" : 1,
   "name" : "sue",
   "age" : 19,
   "type" : 1,
   "status" : "P",
   "favorites" : { "artist" : "Picasso", "food" : "pizza" },
   "finished" : [ 17, 3 ]
   "badges" : [ "blue", "black" ],
   "points" : [ { "points" : 85, "bonus" : 20 }, { "points" : 85, "bonus" : 10 } ]
}`
+ db.users.find({},{name:1,status:1}) - returns all the documents, however only the _id,name and status field is returned to the client application.
+ db.users.find({status:"P"},{name:1,status:1,_id:0}) - returns documents that have status as "P", however only the name and status field is returned to the client application. _**Note:_** - the _id field needs to be explicitly omitted from the result set otherwise it is always included.
+ **Return All But the Excluded Field** - db.users.find({status:"P"},{favorites:0,points:0}).pretty() -  returns all documents that has status value as "P", however the result set has all the fields except for favorites and points.
+ **Return Specific Fields in Embedded Documents** - Use the dot notation to return specific fields in an embedded document.
     * db.users.find({status:"P"},{name:1,status:1,"favorites.food":1}).pretty()
+ **Suppress Specific Fields in Embedded Documents** - Use dot notation to suppress specific fields of an embedded document using a 0 instead of 1.
     * db.users.find({status:"P"},{"favorites.food":0}).pretty()
+ **Projection on Embedded Documents in an Array** - Use dot notation to project specific fields inside documents embedded in an array.
     * db.users.find({status:"A"},{name:1,status:1,"points.bonus":1}).pretty()
     * db.users.find({status:"A"},{name:1,status:1,"points.bonus":0}).pretty() - **does not work with message -  "Projection cannot have a mix of inclusion and exclusion." - ?????**
