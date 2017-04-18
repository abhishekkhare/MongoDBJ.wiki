### Properly use the save, update, and findAndModify commands to mutate existing documents
### Distinguish which parameter finds the documents to change, which mutates them
### Explain the behavior of any update operator with which you are presented
### Recognize when upserts and db.collection.save() will insert documents

All update() operations for a sharded collection must include the shard key or the _id field in the query specification. update() operations without the shard key or the _id field return an error.

- **db.collection.updateOne(filter, update, options)** - updateOne() updates the first matching document in the collection that matches the filter, using the update instructions to apply modifications. If upsert: true and no documents match the filter, updateOne() creates a new document based on the filter criteria and update modifications.
<pre>
db.collection.updateOne(
   <filter>,
   <update>,
   {
     upsert: <boolean>,
     writeConcern: <document>,
     collation: <document>
   }
)
</pre>

- **db.collection.update(filter, update, options)** - By default, the update() method updates a single document. Set the Multi Parameter to update all documents that match the query criteria. If upsert is true and no document matches the query criteria, update() inserts a single document. 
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

- **db.collection.updateMany(filter, update, options)** - Updates multiple documents within the collection based on the filter. 
<pre>
db.collection.updateMany(
   <filter>,
   <update>,
   {
     upsert: <boolean>,
     writeConcern: <document>,
     collation: <document>
   }
)
</pre>
**Examples**
<pre>
1. db.movieDetails.find({title: "The Martian"}).pretty()
2. db.movieDetails.updateOne({title: "The Martian"},{$unset:{poster: ""}})
3. db.movieDetails.updateOne({title: "The Martian"},{$unset:{awards: ""}})
4. db.movieDetails.updateOne({title: "The Martian"},{ $set: {poster: "http://ia.media-imdb.com/images/M/MV5BMTc2MTQ3MDA1Nl5BMl5BanBnXkFtZTgwODA3OTI4NjE@._V1_SX300.jpg"} })
5. db.movieDetails.updateOne({title: "The Martian"},{ $set: { "awards" : {"wins" : 8,"nominations" : 14,"text" : "Nominated for 3 Golden Globes. Another 8 wins & 14 nominations." } } });
</pre>

### Operators
1. **Field Update Operators** 

- **$inc** - The $inc operator increments a field by a specified value. To specify a <field> in an embedded document or in an array, use dot notation. The $inc operator accepts positive and negative values. If the field does not exist, $inc creates the field and sets the field to the specified value. Use of the $inc operator on a field with a null value will generate an error. $inc is an atomic operation within a single document.

<pre>
{$inc:{<field1>:<amount1>,<field2>:<amount2>,...}}
1. db.products.updateMany({_id:103},{$inc:{qty:-2}})
2. db.products.updateMany({_id:103},{$inc:{"metrics.orders":1}})
3. db.products.updateMany({sku:"abc123"},{$inc:{quantity:-2,"metrics.orders":1}})
4. db.movieDetails.updateOne({title: "The Martian"},{$inc:{"tomato.reviews":3,"tomato.userReviews":25}}) [increases the review count by 3 and userReviews count by 25]
</pre>
   * **$mul** - `{$mul:{field:<number>}}` - Multiply the value of a field by a number. The field to update must contain a numeric value. To specify a <field> in an embedded document or in an array, use dot notation. If the field does not exist in a document, $mul creates the field and sets the value to zero of the same numeric type as the multiplier. 
       * `db.products.update({_id:2},{$mul:{price:1.25}})`
       * `db.products.update({_id:2},{$mul:{test:1.25}})`
       * `db.products.updateMany({sku:"abc123"},{$mul:{quantity:2,"metrics.orders":3}})`
   * **$rename** - `{$mul:{field:<number>}}` - The $rename operator updates the name of a field. The new field name must differ from the existing field name. To specify a <field> in an embedded document, use dot notation. The $rename operator logically performs an $unset of both the old name and the new name, and then performs a $set operation with the new name. As such, the operation may not preserve the order of the fields in the document; i.e. the renamed field may move within the document. If the document already has a field with the <newName>, the $rename operator removes that field and renames the specified <field> to <newName>. If the field to rename does not exist in a document, $rename does nothing . For fields in embedded documents, the $rename operator can rename these fields as well as move the fields in and out of embedded documents. $rename does not work if these fields are in array elements.
       * `db.students1.updateMany({},{$rename:{"nmae":"name"}})`
       * `db.students1.update({_id:1},{$rename:{"name.first":"name.fname"}})`
       * `db.students.update({_id:1},{$rename:{'wife':'spouse'}})`
   * **$setOnInsert** - `db.collection.update(<query>,{$setOnInsert:{<field1>:<value1>,...}},{upsert:true})` - If an update operation with upsert: true results in an insert of a document, then $setOnInsert assigns the specified values to the fields in the document. If the update operation does not result in an insert, $setOnInsert does nothing. To specify a <field> in an embedded document or in an array, use dot notation.
       * `db.products.update({_id:1},{$set:{item:"apple"},$setOnInsert:{defaultQty:100}},{upsert:true})` - updates the existing document, with the item and defaultQty.
       * `db.products.update({_id:4},{$set:{item:"apple"},$setOnInsert:{defaultQty:100}},{upsert:true})` - New document is added to the collection with only data as item and defaultQty.
   * **$set** - `{$set:{<field1>:<value1>,...}}` - The $set operator replaces the value of a field with the specified value. To specify a <field> in an embedded document or in an array, use dot notation. If the field does not exist, $set will add a new field with the specified value, provided that the new field does not violate a type constraint. If you specify a dotted path for a non-existent field, $set will create the embedded documents as needed to fulfill the dotted path to the field. If you specify multiple field-value pairs, $set will update or create each field.
       * `db.products.update({_id:100},{$set:{quantity:500,details:{model:"14Q3",make:"xyz"},tags:["coats","outerwear","clothing"]}})` -  updates the existing field values.
       * `db.products.update({_id:100},{$set:{quantity:500,details:{model:"14Q3",make:"xyz",season:"winter"},tags:["coats","outerwear","clothing","fashion"]}})` - adds the new value to the document(season:"winter") and array("fashion").
       * `db.products.update({_id:100},{$set:{"details.make":"zzz"}})` -  updates using dot notation.
       * `db.products.update({_id:100 },{$set:{"tags.1":"rain gear","ratings.0.rating": 2}})` - updating array items.
   * **$unset** - `{$unset:{<field1>:"",...}}` - The $unset operator deletes a particular field. The specified value in the $unset expression (i.e. "") does not impact the operation. To specify a <field> in an embedded document or in an array, use dot notation. If the field does not exist, then $unset does nothing (i.e. no operation). When used with $ to match an array element, $unset replaces the matching element with null rather than removing the matching element from the array. This behavior keeps consistent the array size and element positions.
   * **$min** - `{$min:{<field1>:<value1>,...}}` - The $min updates the value of the field to a specified value if the specified value is less than the current value of the field.To specify a <field> in an embedded document or in an array, use dot notation. If the field does not exists, the $min operator sets the field to the specified value.
       * `db.products.update({_id:3},{$min:{"quantity":20,"ratings.0.rating":4}})`
       * `db.products.update({_id:3},{$min:{"quantity":10}})`
       * `db.products.update({_id:3},{$min:{"quality":4}})` - field does not exists, it is created with the specified value.
   * **$max** - `{$max:{<field1>:<value1>,...}}` - The $max operator updates the value of the field to a specified value if the specified value is greater than the current value of the field. If the field does not exists, the $max operator sets the field to the specified value.  
       * `db.products.update({_id:3},{$max:{"quantity":50,"ratings.0.rating":4}})`
       * `db.products.update({_id:3},{$max:{"quantity":100}})`
       * `db.products.update({_id:3},{$max:{"score":40}})` - field does not exists, it is created with the specified value.
   * **$currentDate** - ?????
