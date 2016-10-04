### Key Points ###

+ **findOne:** If multiple documents satisfy the query, this method returns the first document according to the natural order which reflects the order of documents on the disk. In capped collections, natural order is the same as insertion order. If no document satisfies the query it returns null.
+ db.collection.find( <query filter>, <projection> ) 
    * a query filter to specify which documents to return.
    * a query projection to specifies which fields from the matching documents to return.
+ db.users.find({}) or db.users.find() - returns all documents from the collection, with all the data projected to client.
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
+ db.users.find({<field1>: <value1>,<field2>: <value2> ...}) - returns document that match all the conditions.
    * db.users.find({status:"A"}) - returns all document that have status value as "A"
    * db.users.find({status:"A",type:1 }).pretty() - returns all document that have status value as "A" and type value as 1.
+ **Exact Match on the Embedded Document** - db.users.find({favorites:{artist:"Picasso",food:"pizza"}}).pretty()
+ **Equality Match on Fields within an Embedded Document** - db.users.find({"favorites.artist":"Picasso"}).pretty() 
+ _**Note:** in case of matching fields make sure the field is mentioned within ""._
+ **Exact Match on an Array** - To specify equality match on an array, use the query document { <field>: <value> } where <value> is the array to match. Equality matches on the array require that the array field match exactly the specified <value>, including the element order.
    * db.users.find({badges:["blue","black"]}).pretty()
    * db.users.find({finished:[17,3]}).pretty()
+ **Match an Array Element** - Equality matches can specify a single element in the array to match. These specifications match if the array contains at least one element with the specified value.
    * db.users.find({finished:17}).pretty()
    * db.users.find({badges:"black"}).pretty()
+ **Match a Specific Element of an Array** - Equality matches can specify equality matches for an element at a particular index or position of the array using the dot notation.
    * db.users.find({"badges.0": "black"}).pretty()
    * db.users.find({"finished.1":3}).pretty()
    * _**Note** - in case of matching array index with dot notation, the field must be specified within ""._ 
+ **Match a Field in the Embedded Document Using the Array Index** - If you know the array index of the embedded document, you can specify the document using the embedded document’s position using the dot notation.
    * db.users.find( { 'points.0.points':85 } ).pretty()
    * db.users.find( { 'points.1.bonus':10 } ).pretty()
+ 