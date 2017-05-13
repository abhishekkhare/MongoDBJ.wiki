### Properly use the save, update, and findAndModify commands to mutate existing documents
### Distinguish which parameter finds the documents to change, which mutates them
### Explain the behavior of any update operator with which you are presented
### Recognize when upserts and db.collection.save() will insert documents

All update() operations for a sharded collection must include the shard key or the _id field in the query specification. update() operations without the shard key or the _id field return an error.

- **db.collection.save()** - Updates an existing document or inserts a new document, depending on its document parameter.
<pre>
db.products.save( { item: "book", qty: 40 } )
db.products.find()
{ "_id" : ObjectId("59115e557a4618ba0a105571"), "item" : "book", "qty" : 40 }

db.products.save( { _id: 100, item: "water", qty: 30 } )
db.products.find()
{ "_id" : ObjectId("59115e557a4618ba0a105571"), "item" : "book", "qty" : 40 }
{ "_id" : 100, "item" : "water", "qty" : 30 }

db.products.save( { _id : 100, item : "juice" } )
db.products.find()
{ "_id" : ObjectId("59115e557a4618ba0a105571"), "item" : "book", "qty" : 40 }
{ "_id" : 100, "item" : "juice" }

</pre>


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
1. db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,poster:1,_id:0,awards:1}).pretty()
{
	"title" : "Har Dil Jo Pyar Karega...",
	"poster" : "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg"
        "awards" : {
		"wins" : 1,
		"nominations" : 3,
		"text" : "1 win & 3 nominations."
	}
}

2. db.movieDetails.updateOne({title: "Har Dil Jo Pyar Karega..."},{$unset:{poster: ""}})
db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,poster:1,_id:0}).pretty()
{
	"title" : "Har Dil Jo Pyar Karega...",
	"awards" : {
		"wins" : 1,
		"nominations" : 3,
		"text" : "1 win & 3 nominations."
	}
}

3. db.movieDetails.updateOne({title: "Har Dil Jo Pyar Karega..."},{$unset:{awards: ""}})
db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,poster:1,_id:0,awards:1}).pretty()
{ "title" : "Har Dil Jo Pyar Karega..." }

4. db.movieDetails.updateOne({title: "Har Dil Jo Pyar Karega..."},{$set:{poster: "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg"}})
db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,poster:1,_id:0,awards:1}).pretty()
{
	"title" : "Har Dil Jo Pyar Karega...",
	"poster" : "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg"
}

5. db.movieDetails.updateOne({title: "Har Dil Jo Pyar Karega..."},{ $set: {"awards" : {"wins" : 1,"nominations" : 3,"text" : "1 win & 3 nominations."} }})

db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,poster:1,_id:0,awards:1}).pretty()
{
	"title" : "Har Dil Jo Pyar Karega...",
	"poster" : "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg",
	"awards" : {
		"wins" : 1,
		"nominations" : 3,
		"text" : "1 win & 3 nominations."
	}
}

</pre>

### Operators
1. **Field Update Operators** 

- **$inc** - The $inc operator increments a field by a specified value. To specify a <field> in an embedded document or in an array, use dot notation. The $inc operator accepts positive and negative values. If the field does not exist, $inc creates the field and sets the field to the specified value. Use of the $inc operator on a field with a null value will generate an error. $inc is an atomic operation within a single document.

<pre>
{$inc:{field1:amount1,field2:amount2,...}}
db.movieDetails.find({$and:[{year:{$in:[2016,2015]}},{tomato:{$exists:true}},{runtime:{$exists:true}}]},{_id:0,title:1,year:1,"tomato.meter":1,runtime:1,awards:1}).pretty()
{
	"title" : "Slow West",
	"year" : 2015,
	"runtime" : 84,
	"tomato" : {
		"meter" : 92
	},
	"awards" : {
		"wins" : 2,
		"nominations" : 9,
		"text" : "2 wins & 9 nominations."
	}
}
{
	"title" : "Bound to Vengeance",
	"year" : 2015,
	"runtime" : 93,
	"awards" : {
		"wins" : 0,
		"nominations" : 0,
		"text" : ""
	}
}
{
	"title" : "Woman in Gold",
	"year" : 2015,
	"runtime" : 109,
	"tomato" : {
		"meter" : 54
	},
	"awards" : {
		"wins" : 0,
		"nominations" : 1,
		"text" : "1 nomination."
	}
}
{
	"title" : "Jurassic World",
	"year" : 2015,
	"runtime" : 124,
	"tomato" : {
		"meter" : 71
	},
	"awards" : {
		"wins" : 1,
		"nominations" : 10,
		"text" : "1 win & 10 nominations."
	}
}
{
	"title" : "Run All Night",
	"year" : 2015,
	"runtime" : 114,
	"tomato" : {
		"meter" : 61
	},
	"awards" : {
		"wins" : 0,
		"nominations" : 0,
		"text" : ""
	}
}
1. db.movieDetails.updateMany({$and:[{year:{$in:[2016,2015]}},{tomato:{$exists:true}},{runtime:{$exists:true}}]},{$inc:{runtime:-2}})
2. db.movieDetails.updateMany({$and:[{year:{$in:[2016,2015]}},{tomato:{$exists:true}},{runtime:{$exists:true}}]},{$inc:{"tomato.meter":-2}}) 

<b>This will fail, since one of the document has tomato.meter = null (Bound to Vengeance)</b>
3. db.movieDetails.updateMany({$and:[{year:{$in:[2016,2015]}},{"tomato.meter":{$exists:true}},{runtime:{$exists:true}}]},{$inc:{"tomato.meter":-2}})

3. db.movieDetails.updateMany({$and:[{year:{$in:[2016,2015]}},{"tomato.meter":{$exists:true}},{runtime:{$exists:true}}]},{$inc:{"tomato.meter":-2, runtime:2}})
4. db.movieDetails.updateOne({title: "The Martian"},{$inc:{"tomato.reviews":3,"tomato.userReviews":25}}) [increases the review count by 3 and userReviews count by 25]
</pre>

- **$mul** - Multiply the value of a field by a number. The field to update must contain a numeric value. To specify a <field> in an embedded document or in an array, use dot notation. **If the field does not exist in a document, $mul creates the field and sets the value to zero of the same numeric type as the multiplier.** 
<pre>
{$mul:{field1:amount1,field2:amount2,...}}
1. db.products.update({_id:103},{$mul:{price:1.25}})
2. db.products.update({_id:103},{$mul:{test:1.25}})
3. db.products.updateMany({},{$mul:{quantity:2,"metrics.orders":3}})
4. db.movieDetails.updateOne({title: "The Martian"},{$mul:{"tomato.reviews":2,"tomato.userReviews":0.5}}) [multiply the review count by 2 and userReviews count by 0.5]
</pre>

- **$rename** - The $rename operator updates the name of a field. The new field name must differ from the existing field name. To specify a <field> in an embedded document, use dot notation. <b>The $rename operator logically performs an $unset of both the old name and the new name, and then performs a $set operation with the new name. As such, the operation may not preserve the order of the fields in the document; i.e. the renamed field may move within the document. If the document already has a field with the <newName>, the $rename operator removes that field and renames the specified <field> to <newName>. If the field to rename does not exist in a document, $rename does nothing . For fields in embedded documents, the $rename operator can rename these fields as well as move the fields in and out of embedded documents. $rename does not work if these fields are in array elements.</b>.
<pre>
{$rename:{field1:newName1,field2:newName2,...}}

db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,poster:1,_id:0,actors:1,awards:1}).pretty()
{
	"title" : "Har Dil Jo Pyar Karega...",
	"actors" : [
		"Salman Khan",
		"Preity Zinta",
		"Rani Mukerji",
		"Shah Rukh Khan"
	],
	"poster" : "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg",
	"awards" : {
		"wins" : 1,
		"nominations" : 3,
		"text" : "1 win & 3 nominations."
	}
}

1. db.movieDetails.updateMany({title: "Har Dil Jo Pyar Karega..."},{$rename:{"poster":"photo"}}) <b>Quotes are required</b>
db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,photo:1,_id:0,actors:1,awards:1}).pretty()
{
	"actors" : [
		"Salman Khan",
		"Preity Zinta",
		"Rani Mukerji",
		"Shah Rukh Khan"
	],
	"awards" : {
		"wins" : 1,
		"nominations" : 3,
		"text" : "1 win & 3 nominations."
	},
	"title" : "Har Dil Jo Pyar Karega...",
	"photo" : "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg"
}

2. db.movieDetails.updateMany({title: "Har Dil Jo Pyar Karega..."},{$rename:{"awards.wins":"awards.winner"}})
db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,photo:1,_id:0,actors:1,awards:1}).pretty()
{
	"actors" : [
		"Salman Khan",
		"Preity Zinta",
		"Rani Mukerji",
		"Shah Rukh Khan"
	],
	"awards" : {
		"nominations" : 3,
		"text" : "1 win & 3 nominations.",
		"winner" : 1
	},
	"title" : "Har Dil Jo Pyar Karega...",
	"photo" : "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg"
}

3. db.movieDetails.updateMany({title: "Har Dil Jo Pyar Karega..."},{$rename:{"awards.winner":"winner"}})
db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,photo:1,_id:0,actors:1,awards:1,winner:1}).pretty()
{
	"actors" : [
		"Salman Khan",
		"Preity Zinta",
		"Rani Mukerji",
		"Shah Rukh Khan"
	],
	"awards" : {
		"nominations" : 3,
		"text" : "1 win & 3 nominations."
	},
	"title" : "Har Dil Jo Pyar Karega...",
	"photo" : "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg",
	"winner" : 1
}
db.movieDetails.updateMany({title: "Har Dil Jo Pyar Karega..."},{$rename:{"actors":"hero"}})
db.movieDetails.find({title: "Har Dil Jo Pyar Karega..."},{title:1,photo:1,_id:0,hero:1,awards:1,winner:1}).pretty()
{
	"awards" : {
		"nominations" : 3,
		"text" : "1 win & 3 nominations."
	},
	"title" : "Har Dil Jo Pyar Karega...",
	"photo" : "http://ia.media-imdb.com/images/M/MV5BMjY1NzQ4NzM2OF5BMl5BanBnXkFtZTcwMzY1ODgzMQ@@._V1_SX300.jpg",
	"winner" : 1,
	"hero" : [
		"Salman Khan",
		"Preity Zinta",
		"Rani Mukerji",
		"Shah Rukh Khan"
	]
}
</pre>

- **$setOnInsert** - If an update operation with upsert: true results in an insert of a document, then $setOnInsert assigns the specified values to the fields in the document. If the update operation does not result in an insert, $setOnInsert does nothing. To specify a <field> in an embedded document or in an array, use dot notation.
<pre>
- db.collection.update(query,{$setOnInsert:{field1:value1,...}},{upsert:true})

1. db.products.find({_id:1})
2. db.products.update({_id:1},{$set:{item:"apple"},$setOnInsert:{defaultQty:100}},{upsert:true}) 
3. db.products.find({_id:1})
{ "_id" : 1, "item" : "apple", "defaultQty" : 100 }
4. db.products.update({_id:1},{$set:{item:"grapes"},$setOnInsert:{defaultQty:101}},{upsert:true})
5. db.products.find({_id:1})
{ "_id" : 1, "item" : "grapes", "defaultQty" : 100 }
</pre>
<i>Notice that Query 2 will add a document to the collection if _id=1 does not exists, it will also add the defaultQty as 100. However Query 4 will update the item field, but since this is not an insert anymore it will not change the defaultQty value<i/>

- **$set** - The $set operator replaces the value of a field with the specified value. To specify a <field> in an embedded document or in an array, use dot notation. If the field does not exist, $set will add a new field with the specified value, provided that the new field does not violate a type constraint. If you specify a dotted path for a non-existent field, $set will create the embedded documents as needed to fulfill the dotted path to the field. If you specify multiple field-value pairs, $set will update or create each field.

<pre>
{$set:{field1:value1,...}}
1. db.products.update({_id:100},{$set:{quantity:500,details:{model:"14Q3",make:"xyz"},tags:["coats","outerwear","clothing"]}},{upsert:true}) [adds a new document to the collections, if one does not exists]
db.products.find({_id:100})
{ "_id" : 100, "quantity" : 500, "details" : { "model" : "14Q3", "make" : "xyz" }, "tags" : [ "coats", "outerwear", "clothing" ] }

2. db.products.update({_id:100},{$set:{quantity:501,details:{model:"14Q4",make:"xyza"},tags:["coats","outerwear","clothing"]}}) [updates the existing field values.]
db.products.find({_id:100})
{ "_id" : 100, "quantity" : 501, "details" : { "model" : "14Q4", "make" : "xyza" }, "tags" : [ "coats", "outerwear", "clothing" ] }

3. db.products.update({_id:100},{$set:{quantity:500,details:{model:"14Q4",make:"xyza",season:"winter"},tags:["coats","outerwear","clothing","fashion"]}}) [adds the new value to the document(season:"winter") and array("fashion")].
db.products.find({_id:100})
{ "_id" : 100, "quantity" : 500, "details" : { "model" : "14Q4", "make" : "xyza", "season" : "winter" }, "tags" : [ "coats", "outerwear", "clothing", "fashion" ] }

4. db.products.update({_id:100},{$set:{"details.make":"zzz"}})   [updates using dot notation.]
db.products.find({_id:100})
{ "_id" : 100, "quantity" : 500, "details" : { "model" : "14Q4", "make" : "zzz", "season" : "winter" }, "tags" : [ "coats", "outerwear", "clothing", "fashion" ] }

5. db.products.update({_id:100 },{$set:{"tags.1":"rain gear","ratings.0.rating": 2}}) [updating array items.]
db.products.find({_id:100})
{ "_id" : 100, "quantity" : 500, "details" : { "model" : "14Q4", "make" : "zzz", "season" : "winter" }, "tags" : [ "coats", "rain gear", "clothing", "fashion" ], "ratings" : { "0" : { "rating" : 2 } } }
</pre>
 
- **$unset** - The $unset operator deletes a particular field. The specified value in the $unset expression (i.e. "") does not impact the operation. To specify a <field> in an embedded document or in an array, use dot notation. If the field does not exist, then $unset does nothing (i.e. no operation). <b>When used with $ to match an array element, $unset replaces the matching element with null rather than removing the matching element from the array. This behavior keeps consistent the array size and element positions.</b>
<pre>
- {$unset:{field:"",...}}
1. db.products.update({_id:100},{$unset:{quantity:500}})
db.products.find({_id:100})
{ "_id" : 100, "details" : { "model" : "14Q4", "make" : "zzz", "season" : "winter" }, "tags" : [ "coats", "rain gear", "clothing", "fashion" ], "ratings" : { "0" : { "rating" : 2 } } }

2. db.products.update({_id:100},{$unset:{"details.make":""}})
db.products.find({_id:100})
{ "_id" : 100, "details" : { "model" : "14Q4", "season" : "winter" }, "tags" : [ "coats", "rain gear", "clothing", "fashion" ], "ratings" : { "0" : { "rating" : 2 } } }

3. db.products.update({_id:100},{$unset:{"tags.1":""}})
db.products.find({_id:100})
{ "_id" : 100, "details" : { "model" : "14Q4", "season" : "winter" }, "tags" : [ "coats", null, "clothing", "fashion" ], "ratings" : { "0" : { "rating" : 2 } } }
</pre>

- **$min** The $min updates the value of the field to a specified value if the specified value is less than the current value of the field.To specify a <field> in an embedded document or in an array, use dot notation. If the field does not exists, the $min operator sets the field to the specified value.
<pre>
- {$min:{field1:value1,...}}
1. db.products.find(_id:3)
{ "_id" : 3, "quantity" : 20, "ratings" : { "0" : { "rating" : 8 } } }

2. db.products.update({_id:3},{$min:{"quantity":10,"ratings.0.rating":2}})
{ "_id" : 3, "quantity" : 10, "ratings" : { "0" : { "rating" : 2 } } }
db.products.find(_id:3)
{ "_id" : 3, "quantity" : 10, "ratings" : { "0" : { "rating" : 2 } } }

3. db.products.update({_id:3},{$min:{"quantity":50}}) [No effect since the value of quantity is already less than 50] 
db.products.find(_id:3)
{ "_id" : 3, "quantity" : 10, "ratings" : { "0" : { "rating" : 2 } } }

4. db.products.update({_id:3},{$min:{"quality":4}})  [field does not exists, it is created with the specified value. No Upsert true required. Its only useful if the document is not found in the collection]
db.products.find(_id:3)
{ "_id" : 3, "quantity" : 10, "ratings" : { "0" : { "rating" : 2 } }, "quality" : 4 }
</pre>

- **$max** - The $max operator updates the value of the field to a specified value if the specified value is greater than the current value of the field. If the field does not exists, the $max operator sets the field to the specified value.  
<pre>
- {$max:{field1:value1,...}}
1. db.products.update({_id:3},{$max:{"quantity":50,"ratings.1.rating":4}})
db.products.find({_id:3})
{ "_id" : 3, "quantity" : 50, "ratings" : { "0" : { "rating" : 4 }, "1" : { "rating" : 4 } }, "quality" : 4 }

2. db.products.update({_id:3},{$max:{"quantity":40}})
 db.products.find({_id:3})
{ "_id" : 3, "quantity" : 50, "ratings" : { "0" : { "rating" : 4 }, "1" : { "rating" : 4 } }, "quality" : 4 }

3. db.products.update({_id:3},{$max:{"score":40}}) [field does not exists, it is created with the specified value.]
 db.products.find({_id:3})
{ "_id" : 3, "quantity" : 50, "ratings" : { "0" : { "rating" : 4 }, "1" : { "rating" : 4 } }, "quality" : 4, "score" : 40 }
</pre>

- **$currentDate** - ?????

2. **Array Update Operators** 

- **$** - `{"<array>.$":value}` - The positional $ operator identifies an element in an array to update without explicitly specifying the position of the element in the array.
       * the positional $ operator acts as a placeholder for the first element that matches the query document
       * the array field must appear as part of the query document.
       * `db.collection.update({<array>:value ...},{<update operator>:{"<array>.$":value}})`
       * Do not use the positional operator $ with upsert operations because inserts will use the $ as a field name in the inserted document.
       * `db.students.update({_id: 1,grades: 80 },{$set:{"grades.$":82}})`
       * The positional $ operator facilitates updates to arrays that contain embedded documents. Use the positional $ operator to access the fields in the embedded documents with the dot notation on the $ operator.
       * `db.collection.update({<query selector>},{<update operator>:{"array.$.field":value}})`

<pre>
1. db.students.find()
{ "_id" : 1, "grades" : [ 80, 85, 90 ] }
{ "_id" : 2, "grades" : [ 88, 90, 92 ] }
{ "_id" : 3, "grades" : [ 85, 100, 90 ] }

2. db.students.update({ _id: 1, grades: 80 },{ $set:{"grades.$":82}})
db.students.find({_id:1})
{ "_id" : 1, "grades" : [ 82, 85, 90 ] }

3. db.students.update({ _id: 1, grades: 82 },{ $set:{"grades":82}})
db.students.find({_id:1})
{ "_id" : 1, "grades" : 82 } [Array has be removed and single field grades is created with value 82]

db.students.find().pretty()
{ "_id" : 1, "grades" : 84 }
{ "_id" : 2, "grades" : [ 88, 90, 90 ] }
{ "_id" : 3, "grades" : [ 85, 100, 90 ] }

db.students.updateMany({ grades: 90 },{ $set:{"grades.$":92}})

db.students.find().pretty()
{ "_id" : 1, "grades" : 84 }
{ "_id" : 2, "grades" : [ 88, 92, 90 ] }
{ "_id" : 3, "grades" : [ 85, 100, 92 ] }

<b>Notice that only a single elements within each array is modified.</b>

db.students.updateMany({_id:2 },{ $set:{"grades.$":92}})
<b>The positional operator did not find the match needed from the query. Unexpanded update: grades.$</b>

4. db.students.find({_id:4}).pretty()
{
	"_id" : 4,
	"grades" : [
		{
			"grade" : 80,
			"mean" : 75,
			"std" : 8
		},
		{
			"grade" : 85,
			"mean" : 90,
			"std" : 5
		},
		{
			"grade" : 90,
			"mean" : 85,
			"std" : 3
		}
	]
}
5. db.students.update({ _id: 4, "grades.grade": 85 },{ $set:{"grades.$.std":6}})
db.students.find({_id:4}).pretty()
{
	"_id" : 4,
	"grades" : [
		{
			"grade" : 80,
			"mean" : 75,
			"std" : 8
		},
		{
			"grade" : 85,
			"mean" : 90,
			"std" : 6
		},
		{
			"grade" : 90,
			"mean" : 85,
			"std" : 3
		}
	]
}
6. db.students.update({_id:4,grades:{$elemMatch:{grade:{$lte:90},mean:{$gt:80}}}},{$set:{"grades.$.std":10}})
db.students.find({_id:4}).pretty()
{
	"_id" : 4,
	"grades" : [
		{
			"grade" : 80,
			"mean" : 75,
			"std" : 8
		},
		{
			"grade" : 85,
			"mean" : 90,
			"std" : 10
		},
		{
			"grade" : 90,
			"mean" : 85,
			"std" : 3
		}
	]
}

7.
</pre>
<i>Notice the difference between Query 2 and 3. Using the $ operator was were able to tell which item of array to be modified. Without the $ operator, the entire array was modified.</i>


- **$addToSet** - The $addToSet operator adds a value to an array unless the value is already present, in which case $addToSet does nothing to that array. To specify a <field> in an embedded document or in an array, use dot notation. To add each element of the value separately, use the $each modifier with $addToSet.
       * $addToSet only ensures that there are no duplicate items added to the set and does not affect existing duplicate elements. $addToSet does not guarantee a particular ordering of elements in the modified set. If the field is absent in the document to update, $addToSet creates the array field with the specified value as its element.If the field is not an array, the operation will fail.
       * If the value is an array, $addToSet appends the whole array as a single element.
<pre>
 - {$addToSet:{field1:value1,...}}
1. db.test.find({_id:1})
{ "_id" : 1, "letters" : [ "a", "b" ] }

2. db.test.update({ _id: 1 },{ $addToSet: {letters: [ "c", "d" ] } })
db.test.find({_id:1})
{ "_id" : 1, "letters" : [ "a", "b", [ "c", "d" ] ] }

3. db.inventory.find({_id:1})
{ "_id" : 1, "item" : "polarizing_filter", "tags" : [ "electronics", "camera" ] }
db.inventory.update({_id:1},{$addToSet:{tags:"accessories"}})
db.inventory.find({_id:1})
{ "_id" : 1, "item" : "polarizing_filter", "tags" : [ "electronics", "camera", "accessories" ] }

4. db.inventory.update({_id:1},{$addToSet:{tags:"camera"}}) [duplicates are simply ignored]
db.inventory.find({_id:1})
{ "_id" : 1, "item" : "polarizing_filter", "tags" : [ "electronics", "camera", "accessories" ] }

5. db.inventory.find({_id:2})
{ "_id" : 2, "item" : "cable", "tags" : [ "electronics", "supplies" ] }
db.inventory.update({ _id: 2 },{ $addToSet: { tags: [ "camera", "electronics", "accessories" ] } })
db.inventory.find({_id:2})
{ "_id" : 2, "item" : "cable", "tags" : [ "electronics", "supplies", [ "camera", "electronics", "accessories" ] ] }

6. db.inventory.find({_id:3})
{ "_id" : 3, "item" : "cable", "tags" : [ "electronics", "supplies" ] }
db.inventory.update({ _id: 3 },{ $addToSet: { tags: { $each: [ "camera", "electronics", "accessories" ] } } })
{ "_id" : 3, "item" : "cable", "tags" : [ "electronics", "supplies", "camera", "accessories" ] }
</pre>
<i>Queury 5 and 6 explain the difference between usage of $each. The <b>$each</b> modifier allows the $addToSet operator to add multiple values to the array field.
</i>

- **$pop** - The $pop operator removes the first or last element of an array. Pass $pop a value of -1 to remove the first element of an array and 1 to remove the last element in an array. The $pop operation fails if the <field> is not an array. <b>If the $pop operator removes the last item in the <field>, the <field> will then hold an empty array.</b>
<pre>
- {$pop:{field:-1|1,...}}
1. db.students.find({_id:10})
{ "_id" : 10, "scores" : [ 8, 9, 10 ] }

2. db.students.update( { _id: 10 }, { $pop: { scores: 1 } } )
db.students.find({_id:10})
{ "_id" : 10, "scores" : [ 8, 9 ] }

3. db.students.update( { _id: 10 }, { $pop: { scores: -1 } } )
db.students.find({_id:10})
{ "_id" : 10, "scores" : [ 9 ] }

4. db.students.update( { _id: 10 }, { $pop: { scores: -1 } } )
db.students.find({_id:10})
{ "_id" : 10, "scores" : [ ] }
</pre>

- **$pullAll** -The $pullAll operator removes all instances of the specified values from an existing array. Unlike the $pull operator that removes elements by specifying a query, $pullAll removes elements that match the listed values.

<pre>
- {$pullAll:{field1:[value1,value2...],...}}
1. db.survey.find({_id:1})
{ "_id" : 1, "scores" : [ 0, 2, 5, 5, 1, 0 ] }

2. db.survey.update( { _id: 1 }, { $pullAll: { scores: [ 0, 5 ] } } )
db.survey.find({_id:1})
{ "_id" : 1, "scores" : [ 2, 1 ] }

3. db.survey.update( { _id: 1 }, { $pullAll: { scores: [ 2, 1 ] } } )
db.survey.find({_id:1})
{ "_id" : 1, "scores" : [ ] }
</pre>

- **$pull** - The $pull operator removes from an existing array all instances of a value or values that match a specified condition. If you specify a <condition> and the array elements are embedded documents, $pull operator applies the <condition> as if each array element were a document in a collection. 
       *If you specify a <condition> and the array elements are embedded documents, $pull operator applies the <condition> as if each array element were a document in a collection. 
       * If the specified <value> to remove is an array, $pull removes only the elements in the array that match the specified <value> exactly, including order.
       * If the specified <value> to remove is a document, $pull removes only the elements in the array that have the exact same fields and values. The ordering of the fields can differ.

<pre>
- { $pull: {field1: value|condition, field2: value|condition, ... } }

1. db.stores.find()
{ "_id" : 1, "fruits" : [ "apples", "pears", "oranges", "grapes", "bananas" ], "vegetables" : [ "carrots", "celery", "squash", "carrots" ] }
{ "_id" : 2, "fruits" : [ "plums", "kiwis", "oranges", "bananas", "apples" ], "vegetables" : [ "broccoli", "zucchini", "carrots", "onions" ] }
{ "_id" : 3, "fruits" : [ "apples", "pears", "oranges", "grapes", "bananas" ], "vegetables" : [ "carrots", "celery", "squash", "carrots" ] }

2. db.stores.update({},{$pull:{fruits:{$in:["apples","oranges"]},vegetables:"carrots"}},{multi:true})
db.stores.find()
{ "_id" : 1, "fruits" : [ "pears", "grapes", "bananas" ], "vegetables" : [ "celery", "squash" ] }
{ "_id" : 2, "fruits" : [ "plums", "kiwis", "bananas" ], "vegetables" : [ "broccoli", "zucchini", "onions" ] }
{ "_id" : 3, "fruits" : [ "pears", "grapes", "bananas" ], "vegetables" : [ "celery", "squash" ] }

3. db.stores.update({_id:3},{$pull:{fruits:{$in:["apples","oranges"]},vegetables:"carrots"}})
db.stores.find()
{ "_id" : 1, "fruits" : [ "pears", "grapes", "bananas" ], "vegetables" : [ "celery", "squash" ] }
{ "_id" : 2, "fruits" : [ "plums", "kiwis", "oranges", "bananas", "apples" ], "vegetables" : [ "broccoli", "zucchini", "carrots", "onions" ] }
{ "_id" : 3, "fruits" : [ "pears", "grapes", "bananas" ], "vegetables" : [ "celery", "squash" ] }

4. db.profiles.find()
{ "_id" : 1, "votes" : [ 3, 5, 6, 7, 7, 8 ] }

5. db.profiles.update( {_id:1},{$pull:{votes:{$gte:6}}})
db.profiles.find()
{ "_id" : 1, "votes" : [ 3, 5 ] }

6. db.survey.find()
{ "_id" : 11, "results" : [ { "item" : "A", "score" : 5 }, { "item" : "B", "score" : 8, "comment" : "Strongly agree" } ] }
{ "_id" : 22, "results" : [ { "item" : "C", "score" : 8, "comment" : "Strongly agree" }, { "item" : "B", "score" : 4 } ] }

7. db.survey.update({ },{ $pull: { results: { score: 8 , item: "B" } } },{ multi: true })
db.survey.find()
{ "_id" : 1, "scores" : [ ] }
{ "_id" : 11, "results" : [ { "item" : "A", "score" : 5 } ] }
{ "_id" : 22, "results" : [ { "item" : "C", "score" : 8, "comment" : "Strongly agree" }, { "item" : "B", "score" : 4 } ] }

</pre>
<i>$pull wiht $elematch - ?????</i>

- **$push** - The $push operator appends a specified value to an array.
            * If the field is absent in the document to update, $push adds the array field with the value as its element.
            * If the field is not an array, the operation will fail.
            * If the value is an array, $push appends the whole array as a single element. To add each element of the value separately, use the $each modifier with $push.
            * You can use the $push operator with the following modifiers:
            

- $each - Appends multiple values to the array field.
- $slice - Limits the number of array elements. Requires the use of the $each modifier.
- $sort - Orders elements of the array. Requires the use of the $each modifier. $sort is only available when used with both $each and $slice.
- $position - Specifies the location in the array at which to insert the new elements. Requires the use of the $each modifier. Without the $position modifier, the $push appends the elements to the end of the array.


<pre>
- {$push:{field1: value1, ...}}

1. db.students.find({_id:10})
{ "_id" : 10, "scores" : [ ] }

2. db.students.update({ _id: 10},{ $push: { scores: 89 } })
db.students.find({_id:10})
{ "_id" : 10, "scores" : [ 89 ] }

3. db.students.update({ _id:10},{ $push: { scores: { $each: [ 90, 92, 85 ] } } })
db.students.find({_id:10})
{ "_id" : 10, "scores" : [ 89, 90, 92, 85 ] }

4. db.students.find({_id:5})
{ "_id" : 5, "quizzes" : [ { "wk" : 1, "score" : 10 }, { "wk" : 2, "score" : 8 }, { "wk" : 3, "score" : 5 }, { "wk" : 4, "score" : 6 } ] }

5. db.students.update(
   { _id: 5 },
   {
     $push: {
       quizzes: {
          $each: [ { wk: 5, score: 8 }, { wk: 6, score: 7 }, { wk: 7, score: 6 } ],
          $sort: { score: -1 },
          $slice: 3
       }
     }
   }
)

db.students.find({_id:5})
{ "_id" : 5, "quizzes" : [ { "wk" : 1, "score" : 10 }, { "wk" : 2, "score" : 8 }, { "wk" : 5, "score" : 8 } ] }


6. db.students.find({_id:10})
{ "_id" : 10, "scores" : [ 89, 90, 92, 85 ] }

7. db.students.update({_id:10},{$push: {scores: {$each: [ 20, 30 ],$position: 2}}})
db.students.find({_id:10})
{ "_id" : 10, "scores" : [ 89, 90, 20, 30, 92, 85 ] }
</pre>

<i>
In Query 5 
<li> the $each modifier to add multiple documents to the quizzes array</li>
<li> the $sort modifier to sort all the elements of the modified quizzes array by the score field in descending order, and</li>
<li> the $slice modifier to keep only the first three sorted elements of the quizzes array.</li> </i>