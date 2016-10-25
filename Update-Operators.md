1. **Field Update Operators** 
   * **$inc** - `{$inc:{<field1>:<amount1>,<field2>:<amount2>,...}}` - The $inc operator increments a field by a specified value. To specify a <field> in an embedded document or in an array, use dot notation. The $inc operator accepts positive and negative values. If the field does not exist, $inc creates the field and sets the field to the specified value. Use of the $inc operator on a field with a null value will generate an error. $inc is an atomic operation within a single document.
       * `db.products.updateMany({sku:"abc123"},{$inc:{quantity:-2}})`
       * `db.products.updateMany({sku:"abc123"},{$inc:{"metrics.orders":1}})`
       * `db.products.updateMany({sku:"abc123"},{$inc:{quantity:-2,"metrics.orders":1}})` 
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
2. **Array Update Operators** 
   * **$** - `{"<array>.$":value}` - The positional $ operator identifies an element in an array to update without explicitly specifying the position of the element in the array.
       * the positional $ operator acts as a placeholder for the first element that matches the query document
       * the array field must appear as part of the query document.
       * `db.collection.update({<array>:value ...},{<update operator>:{"<array>.$":value}})`
       * Do not use the positional operator $ with upsert operations because inserts will use the $ as a field name in the inserted document.
       * `db.students.update({_id: 1,grades: 80 },{$set:{"grades.$":82}})`
       * The positional $ operator facilitates updates to arrays that contain embedded documents. Use the positional $ operator to access the fields in the embedded documents with the dot notation on the $ operator.
       * `db.collection.update({<query selector>},{<update operator>:{"array.$.field":value}})`
   * **$addToSet** - `{$addToSet:{<field1>:<value1>,...}}` - The $addToSet operator adds a value to an array unless the value is already present, in which case $addToSet does nothing to that array. To specify a <field> in an embedded document or in an array, use dot notation.
       * $addToSet only ensures that there are no duplicate items added to the set and does not affect existing duplicate elements. $addToSet does not guarantee a particular ordering of elements in the modified set. If the field is absent in the document to update, $addToSet creates the array field with the specified value as its element.If the field is not an array, the operation will fail.
       * If the value is an array, $addToSet appends the whole array as a single element. `{_id:1,letters:["a","b"]}` - `db.test.update({_id: 1},{$addToSet:{letters:["c","d"]}})` - `{_id:1,letters:["a","b",["c","d"]]}`.
   * **$pop** - `{$pop:{<field>:<-1|1>,...}}` - The $pop operator removes the first or last element of an array. Pass $pop a value of -1 to remove the first element of an array and 1 to remove the last element in an array. The $pop operation fails if the <field> is not an array.If the $pop operator removes the last item in the <field>, the <field> will then hold an empty array.
   * **$pullAll** - `{$pullAll:{<field1>:[<value1>,<value2>...],...}}` - The $pullAll operator removes all instances of the specified values from an existing array. Unlike the $pull operator that removes elements by specifying a query, $pullAll removes elements that match the listed values.
   * **$pull** - `{ $pull: { <field1>: <value|condition>, <field2>: <value|condition>, ... } }` - The $pull operator removes from an existing array all instances of a value or values that match a specified condition. If you specify a <condition> and the array elements are embedded documents, $pull operator applies the <condition> as if each array element were a document in a collection. 
       *If you specify a <condition> and the array elements are embedded documents, $pull operator applies the <condition> as if each array element were a document in a collection. 
       * If the specified <value> to remove is an array, $pull removes only the elements in the array that match the specified <value> exactly, including order.
       * If the specified <value> to remove is a document, $pull removes only the elements in the array that have the exact same fields and values. The ordering of the fields can differ.
       * `db.stores.update({_id:1},{$pull:{fruits:{$in:["apples","oranges"]},vegetables:"carrots"}},{multi:true})`
       * `db.profiles.update( {_id:1},{$pull:{votes:{$gte:6}}})`
       * `db.survey.update({$or:[{_id:4},{_id:5}]},{$pull:{results:{score: 8 ,item: "B"}}},{multi: true})`

       



