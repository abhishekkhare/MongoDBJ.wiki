### Understand the types of indexes available in MongoDB
- Creating Indexes

          * Know how to create an index
          * Know that the _id field is created implicitly if you do not supply one

- Single Field Indexes
     
        * Recognize single-field indexes
        * Know when a single-field index is used (and when it is not)
               * for .find() queries
               * for .update() queries
               * for .remove() queries
        * Know how to create a single-field index on a field in a subdocument

- Compound Indexes
- Multikey Indexes
- Special Indexes
- Geo Indexes
- Text Indexes
### Know the options you can have for an index
- TTL
- Sparse
- Unique
### Know how to improve the efficiency of a query using indexes
### Understand the write performance costs of indexes


In MongoDB the indexes are arranged in the form of B-Tree. Indexing actually slows down the writes but the reads become much faster.

- **Create Index**

keys - document - A document that contains the field and value pairs where the field is the index key and the value describes the type of index for that field. For an ascending index on a field, specify a value of 1; for descending index, specify a value of -1.

options - document - Optional. A document that contains a set of options that controls the creation of the index. 

<pre>
- db.collection.createIndex(keys, options)
- db.collection.dropIndex(index) [Drops or removes the specified index from a collection.]
- db.collection.dropIndexes() [Drops all indexes other than the required index on the _id field.]


1. db.bar.find()
{ "_id" : ObjectId("58f7e11673c24bd9cc6c020c"), "a" : 6, "b" : 0 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c020d"), "a" : 9, "b" : 7 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c020e"), "a" : 5, "b" : 10 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c020f"), "a" : 9, "b" : 15 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0210"), "a" : 2, "b" : 4 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0211"), "a" : 4, "b" : 25 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0212"), "a" : 1, "b" : 0 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0213"), "a" : 3, "b" : 42 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0214"), "a" : 7, "b" : 32 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0215"), "a" : 1, "b" : 72 }

2. db.bar.find().sort({a:1,b:1}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "m101.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"$and" : [ ]
		},
		"winningPlan" : {
			"stage" : "SORT",
			"sortPattern" : {
				"a" : 1,
				"b" : 1
			},
			"inputStage" : {
				"stage" : "SORT_KEY_GENERATOR",
				"inputStage" : {
					"stage" : "COLLSCAN",
					"filter" : {
						"$and" : [ ]
					},
					"direction" : "forward"
				}
			}
		},
		"rejectedPlans" : [ ]
	},
	"serverInfo" : {
		"host" : "Abhishek-MBP.hsd1.ca.comcast.net",
		"port" : 27017,
		"version" : "3.2.4",
		"gitVersion" : "e2ee9ffcf9f5a94fad76802e28cc978718bb7a30"
	},
	"ok" : 1
}

3. db.bar.createIndex( { a: 1 } )
db.bar.getIndexes() 
[
	{
		"v" : 1,
		"key" : {
			"_id" : 1
		},
		"name" : "_id_",
		"ns" : "m101.bar"
	},
	{
		"v" : 1,
		"key" : {
			"a" : 1
		},
		"name" : "a_1",
		"ns" : "m101.bar"
	}
]

4. db.bar.createIndex( { a: 1,b:1 } )
db.bar.getIndexes()
[
	{
		"v" : 1,
		"key" : {
			"_id" : 1
		},
		"name" : "_id_",
		"ns" : "m101.bar"
	},
	{
		"v" : 1,
		"key" : {
			"a" : 1
		},
		"name" : "a_1",
		"ns" : "m101.bar"
	},
	{
		"v" : 1,
		"key" : {
			"a" : 1,
			"b" : 1
		},
		"name" : "a_1_b_1",
		"ns" : "m101.bar"
	}
]
5. 
</pre>
<i>
<li>Query 2 - Notice it uses COLLSCAN since no index on the table has been defined.</li>
<li>if we run Query 2 after Query 3, still it will show COLLSCAN, since the index is created on only on 'a' and the sort uses both 'a' and 'b'</li>
<li>if we run Query 2 after Query 4, now it shows "stage" : "IXSCAN", indicating the now the sort used index - 'a_1_b_1'</li>
</i>
