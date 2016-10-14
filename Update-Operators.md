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


