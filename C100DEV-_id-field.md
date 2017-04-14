In MongoDB, each document stored in a collection requires a unique _id field that acts as a primary key. If an inserted document omits the _id field, the MongoDB driver automatically generates an ObjectId for the _id field.

This also applies to documents inserted through update operations with upsert: true.

The _id field has the following behavior and constraints:

- By default, MongoDB creates a unique index on the _id field during the creation of a collection.
- The _id field is always the first field in the documents. If the server receives a document that does not have the _id field first, then the server will move the field to the beginning.
- The _id field may contain values of any BSON data type, other than an array.
- The _id field can be a document itself.
<pre>
db.foo.insert({"_id":{"name":"abhishek","class":"m101j"}, "hometown":"Lucknow"})
WriteResult({ "nInserted" : 1 })

db.foo.find()
{ "_id" : { "name" : "abhishek", "class" : "m101j" }, "hometown" : "Lucknow" }
</pre>
<i> This is called a compound ID and the only requirement is that, it needs to be unique.</i>