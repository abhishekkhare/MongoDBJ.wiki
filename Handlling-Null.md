* Data Sample `db.users1.insert([{"_id":900,"name":null },{"_id":901 },{"_id":902,"name":"Abhi"}])`
* **Equality Filter** - The { name : null } query matches documents that either contain the name field whose value is null or that do not contain the name field.
     * `db.users1.find({name:null}) --> { "_id" : 900, "name" : null }{ "_id" : 901 }`
     * If the query uses an index that is sparse, however, then the query will only match null values, not missing fields.
* **Type Check** - The { name : { $type: 10 } } query matches documents that contains the name field whose value is null only; i.e. the value of the item field is of BSON Type Null (i.e. 10) 
     * `db.users1.find({name:{$type:10}}) --> { "_id" : 900, "name" : null }`
* **Existence Check** - The { name : { $exists: false } } query matches documents that do not contain the item field
     * `db.users1.find({name:{ $exists:false}}) --> { "_id" : 901 }`
