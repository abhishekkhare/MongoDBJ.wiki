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

- Collection Scans

           * That a "collection scan" happens when every document in the collection must be checked in order to determine the result set of a query
           * Whether a collection scan will occur, given a query and list of available indexes
           * Why a collection scan is undesirable

- Compound Indexes

         * What a compound index is
         * How to use a prefix of a compound index to satisfy queries

- Multikey Indexes

         * How to distinguish multikey indexes from other index types
         * Restrictions on multikey indexes
         * How many index keys will be created for a particular document in a multikey index

- Sorting with Indexes

         * How to sort with an index
         * How to use a compound index to both filter and sort
         * How to perform a compound sort using a compound index
         * When an index will or will not work for a compound sort

- The .explain() Methods

         * How to create an Explainable object with db.collection.explain() and use it to explain a cursor
         * How to explain a cursor with cursor.explain()
         * The three verbosity settings of explain plans, and what they offer.
         * How to read each type of explain plan to determine things such as:
         * How many documents were returned by the query
         * How many documents were read by the query
         * How many index entries were viewed by the query
         * Which index was used by the query
         * When a collection scan occurs
         * How many index entries were viewed during the query
         * Which shards were involved in the query for a sharded collection
         * How to recognize that a query is covered
         * Whether or not an index was used to sort the query
         * How long the query took (or was estimated to take)
         * Which types of queries can use an index (.find(), .update(), .remove())

- Selecting an Index

         * How an index is chosen when multiple indexes may work
         * When the query optimizer is re-run

- Covered Queries

         * Why covered queries are good for performance
         * How to recognize that a covered query has happened in an explain plan

- Indexing Strategies

         * How to create an index that supports a query that sorts on one field, queries for an exact match on a second field, and does a range query on a third field
         * When an index can be used to sort for a particular query
         * How selective queries are and how much they are likely to benefit from an index

- Effect of Indexes on Write Performance

         * Why indexes can slow down write operations
         * Why document growth is a problem in MMAPv1 for indexes
         * Why update and delete operations can either benefit or suffer in performance due to indexes (but usually benefit)

- Unique Indexes

         * How to create a unique index
         * How to recognize a unique index from the db.collection.getIndexes() command
         * What happens when you try to insert a document with a value that matches an existing document for a unique indexed field
         * How unique compound indexes work
         * What happens if you try to create a unique index on a collection that already contains documents with non-unique values for the unique field(s)

- Sparse Indexes

         * How to create a sparse index
         * How many index keys you will have for a sparse index on a small collection
         * When a sparse index would not automatically be used (ie, for sorting)


- TTL Indexes

         * How to create a TTL index
         * How to recognize a TTL index in the output of db.collection.getIndexes()
         * And recognize the time before deletion occurs
         * Know when deletion of documents will definitely not occur, and when it may occur

- Background Index Creation

         * How to create background indexes
         * What operations can occur if an index is created in the background rather than foreground
         * How the time required to build a background index differs from the time required to build an index in the foreground
         * How using a background index will differ from using an index built in the foreground (hint: you use them the same way)

- Regex on String Fields and Indexes

         * How standard indexes behave with strings fields (as compared to text indexes)
         * How to use indexes most efficiently by anchoring the regex on the left

- Text Indexes
         * How to build a text index
         * How to use a text index to query
         * How to sort results by text score
- 2d and 2dSphere Indexes

         * How to create 2dsphere indexes
         * How to create geoJSON points for a 2dsphere indexed field in MongoDB
         * How to query for geoJSON points:
                  * Within a circle
                  * Near a point
                  * Within a polygon

### Know the options you can have for an index
- TTL
- Sparse
- Unique
### Know how to improve the efficiency of a query using indexes
### Understand the write performance costs of indexes


In MongoDB the indexes are arranged in the form of B-Tree. Indexing actually slows down the writes but the reads become much faster.

**Create Index**

keys - document - A document that contains the field and value pairs where the field is the index key and the value describes the type of index for that field. For an ascending index on a field, specify a value of 1; for descending index, specify a value of -1.

options - document - Optional. A document that contains a set of options that controls the creation of the index. 

<pre>
- db.collection.createIndex(keys, options)
- db.collection.dropIndex(index) [Drops or removes the specified index from a collection.]
db.products.dropIndex("stock_-1_item_-1")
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
db.bar.find().sort({a:1,b:1}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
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
5. db.bar.find().sort({a:1,b:1}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"$and" : [ ]
		},
		"winningPlan" : {
			"stage" : "FETCH",
			"inputStage" : {
				"stage" : "IXSCAN",
				"keyPattern" : {
					"a" : 1,
					"b" : 1
				},
				"indexName" : "a_1_b_1",
				"isMultiKey" : false,
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 1,
				"direction" : "forward",
				"indexBounds" : {
					"a" : [
						"[MinKey, MaxKey]"
					],
					"b" : [
						"[MinKey, MaxKey]"
					]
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

6. db.bar.find().sort({b:1,a:1}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"$and" : [ ]
		},
		"winningPlan" : {
			"stage" : "SORT",
			"sortPattern" : {
				"b" : 1,
				"a" : 1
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

7. db.bar.find().sort({b:-1,a:-1}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"$and" : [ ]
		},
		"winningPlan" : {
			"stage" : "SORT",
			"sortPattern" : {
				"b" : -1,
				"a" : -1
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

db.bar.dropIndex({a:1})
db.bar.dropIndex({a:1,b:1})

db.bar.find()
{ "_id" : ObjectId("58f7e11673c24bd9cc6c020c"), "a" : 6, "b" : 0, "c" : 2 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c020d"), "a" : 9, "b" : 7, "c" : 3 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c020e"), "a" : 5, "b" : 10, "c" : 5 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c020f"), "a" : 9, "b" : 15, "c" : 8 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0210"), "a" : 2, "b" : 4, "c" : 13 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0211"), "a" : 4, "b" : 25, "c" : 21 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0212"), "a" : 1, "b" : 0, "c" : 4 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0213"), "a" : 3, "b" : 42, "c" : 5 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0214"), "a" : 7, "b" : 32, "c" : 9 }
{ "_id" : ObjectId("58f7e11773c24bd9cc6c0215"), "a" : 1, "b" : 72, "c" : 14 }

db.bar.createIndex( { a: 1 } )
db.bar.createIndex( { c: 1,b:1,a:1 } )
db.bar.getIndexes()
[
	{
		"v" : 1,
		"key" : {
			"_id" : 1
		},
		"name" : "_id_",
		"ns" : "video.bar"
	},
	{
		"v" : 1,
		"key" : {
			"a" : 1
		},
		"name" : "a_1",
		"ns" : "video.bar"
	},
	{
		"v" : 1,
		"key" : {
			"c" : 1,
			"b" : 1,
			"a" : 1
		},
		"name" : "c_1_b_1_a_1",
		"ns" : "video.bar"
	}
]
8 . db.bar.find( { b : 1 } ).sort( { c : 1, a : 1 } ).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"b" : {
				"$eq" : 1
			}
		},
		"winningPlan" : {
			"stage" : "SORT",
			"sortPattern" : {
				"c" : 1,
				"a" : 1
			},
			"inputStage" : {
				"stage" : "SORT_KEY_GENERATOR",
				"inputStage" : {
					"stage" : "COLLSCAN",
					"filter" : {
						"b" : {
							"$eq" : 1
						}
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

9 db.bar.find( { c : 1 } ).sort( { a : 1, b : 1 } ).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"c" : {
				"$eq" : 1
			}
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
					"stage" : "FETCH",
					"inputStage" : {
						"stage" : "IXSCAN",
						"keyPattern" : {
							"c" : 1,
							"b" : 1,
							"a" : 1
						},
						"indexName" : "c_1_b_1_a_1",
						"isMultiKey" : false,
						"isUnique" : false,
						"isSparse" : false,
						"isPartial" : false,
						"indexVersion" : 1,
						"direction" : "forward",
						"indexBounds" : {
							"c" : [
								"[1.0, 1.0]"
							],
							"b" : [
								"[MinKey, MaxKey]"
							],
							"a" : [
								"[MinKey, MaxKey]"
							]
						}
					}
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

10 db.bar.find( { a : 1 } ).sort( { b : 1, c : 1 } ).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"a" : {
				"$eq" : 1
			}
		},
		"winningPlan" : {
			"stage" : "SORT",
			"sortPattern" : {
				"b" : 1,
				"c" : 1
			},
			"inputStage" : {
				"stage" : "SORT_KEY_GENERATOR",
				"inputStage" : {
					"stage" : "FETCH",
					"inputStage" : {
						"stage" : "IXSCAN",
						"keyPattern" : {
							"a" : 1
						},
						"indexName" : "a_1",
						"isMultiKey" : false,
						"isUnique" : false,
						"isSparse" : false,
						"isPartial" : false,
						"indexVersion" : 1,
						"direction" : "forward",
						"indexBounds" : {
							"a" : [
								"[1.0, 1.0]"
							]
						}
					}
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

11 db.bar.find( { c : 1 } ).sort( { b : 1, a : 1 } ).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"c" : {
				"$eq" : 1
			}
		},
		"winningPlan" : {
			"stage" : "FETCH",
			"inputStage" : {
				"stage" : "IXSCAN",
				"keyPattern" : {
					"c" : 1,
					"b" : 1,
					"a" : 1
				},
				"indexName" : "c_1_b_1_a_1",
				"isMultiKey" : false,
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 1,
				"direction" : "forward",
				"indexBounds" : {
					"c" : [
						"[1.0, 1.0]"
					],
					"b" : [
						"[MinKey, MaxKey]"
					],
					"a" : [
						"[MinKey, MaxKey]"
					]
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
db.bar.createIndex( { a:1,b:1 } )
12 db.bar.find( { c : 1 } ).sort( { a : 1, b : 1 } ).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"c" : {
				"$eq" : 1
			}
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
					"stage" : "FETCH",
					"inputStage" : {
						"stage" : "IXSCAN",
						"keyPattern" : {
							"c" : 1,
							"b" : 1,
							"a" : 1
						},
						"indexName" : "c_1_b_1_a_1",
						"isMultiKey" : false,
						"isUnique" : false,
						"isSparse" : false,
						"isPartial" : false,
						"indexVersion" : 1,
						"direction" : "forward",
						"indexBounds" : {
							"c" : [
								"[1.0, 1.0]"
							],
							"b" : [
								"[MinKey, MaxKey]"
							],
							"a" : [
								"[MinKey, MaxKey]"
							]
						}
					}
				}
			}
		},
		"rejectedPlans" : [
			{
				"stage" : "FETCH",
				"filter" : {
					"c" : {
						"$eq" : 1
					}
				},
				"inputStage" : {
					"stage" : "IXSCAN",
					"keyPattern" : {
						"a" : 1,
						"b" : 1
					},
					"indexName" : "a_1_b_1",
					"isMultiKey" : false,
					"isUnique" : false,
					"isSparse" : false,
					"isPartial" : false,
					"indexVersion" : 1,
					"direction" : "forward",
					"indexBounds" : {
						"a" : [
							"[MinKey, MaxKey]"
						],
						"b" : [
							"[MinKey, MaxKey]"
						]
					}
				}
			}
		]
	},
	"serverInfo" : {
		"host" : "Abhishek-MBP.hsd1.ca.comcast.net",
		"port" : 27017,
		"version" : "3.2.4",
		"gitVersion" : "e2ee9ffcf9f5a94fad76802e28cc978718bb7a30"
	},
	"ok" : 1
}

db.bar.createIndex( { c:1,a:1,b:1 } )
13 db.bar.find( { c : 1 } ).sort( { a : 1, b : 1 } ).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.bar",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"c" : {
				"$eq" : 1
			}
		},
		"winningPlan" : {
			"stage" : "FETCH",
			"inputStage" : {
				"stage" : "IXSCAN",
				"keyPattern" : {
					"c" : 1,
					"a" : 1,
					"b" : 1
				},
				"indexName" : "c_1_a_1_b_1",
				"isMultiKey" : false,
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 1,
				"direction" : "forward",
				"indexBounds" : {
					"c" : [
						"[1.0, 1.0]"
					],
					"a" : [
						"[MinKey, MaxKey]"
					],
					"b" : [
						"[MinKey, MaxKey]"
					]
				}
			}
		},
		"rejectedPlans" : [
			{
				"stage" : "SORT",
				"sortPattern" : {
					"a" : 1,
					"b" : 1
				},
				"inputStage" : {
					"stage" : "SORT_KEY_GENERATOR",
					"inputStage" : {
						"stage" : "FETCH",
						"inputStage" : {
							"stage" : "IXSCAN",
							"keyPattern" : {
								"c" : 1,
								"b" : 1,
								"a" : 1
							},
							"indexName" : "c_1_b_1_a_1",
							"isMultiKey" : false,
							"isUnique" : false,
							"isSparse" : false,
							"isPartial" : false,
							"indexVersion" : 1,
							"direction" : "forward",
							"indexBounds" : {
								"c" : [
									"[1.0, 1.0]"
								],
								"b" : [
									"[MinKey, MaxKey]"
								],
								"a" : [
									"[MinKey, MaxKey]"
								]
							}
						}
					}
				}
			}
		]
	},
	"serverInfo" : {
		"host" : "Abhishek-MBP.hsd1.ca.comcast.net",
		"port" : 27017,
		"version" : "3.2.4",
		"gitVersion" : "e2ee9ffcf9f5a94fad76802e28cc978718bb7a30"
	},
	"ok" : 1
}
</pre>
<i>
<li>Query 2 - Notice it uses COLLSCAN since no index on the table has been defined.</li>
<li>if we run Query 2 after Query 3, still it will show COLLSCAN, since the index is created on only on 'a' and the sort uses both 'a' and 'b'</li>
<li>if we run Query 2 after Query 4, now it shows "stage" : "IXSCAN", indicating the now the sort used index - 'a_1_b_1'</li>
<li> Query 6 and 7 is still a COLLSCAN since the order of index is a-1_b_1, while the sort order required is b,a</li>
<li>Query 8 is COLLSCAN since no index present as b_1 or b:1,c:1,a:1</li>
<li>Query 9  IXSCAN because of index c:1,b:1,a:1 but has a SORT is still in memory since no index as c:1a:1,b:1</li>
<li>Query 10 IXSCAN because of index a:1 but has a SORT is still in memory since no index as a:1,b:1,c1:1</li>
<li>Query 11 IXSCAN because of index c:1,b:1,a:1 and no in memory sort since find has c and sort can now use c:1,b:1,a:1</li>
<li>Query 12  IXSCAN because of index c:1,b:1,a:1 but has a SORT is still in memory since no index as c:1a:1,b:1. At anytime it will choose one index the satisfy the query.</li>
<li>Query 13 IXSCAN because of index c:1,a:1,b:1 and no in memory sort since find has c and sort can now use c:1,a:1,b:1</li>
</i>

**Single Indexes**

<pre>
1. db.records.find()
{ "_id" : ObjectId("570c04a4ad233577f97dc459"), "score" : 1034, "location" : { "state" : "NY", "city" : "New York" } }

2. db.records.createIndex( { score: 1 } )
db.records.find( { score: { $gt: 10 } } ).explain()

3. db.records.createIndex( { "location.state": 1 } )
db.records.find( { "location.state": "CA" } ).explain()
db.records.find( { "location.city": "Albany", "location.state": "NY" } ).explain()

4. db.records.createIndex( { location: 1 } )
db.records.find( { location: { city: "New York", state: "NY" } } ).explain()

5. db.movieDetails.getIndexes()
[
	{
		"v" : 1,
		"key" : {
			"_id" : 1
		},
		"name" : "_id_",
		"ns" : "video.movieDetails"
	},
	{
		"v" : 1,
		"key" : {
			"tomato" : 1
		},
		"name" : "tomato_1",
		"ns" : "video.movieDetails"
	}
]

6 db.movieDetails.find({"tomato.meter":{$gt:85}}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.movieDetails",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"tomato.meter" : {
				"$gt" : 85
			}
		},
		"winningPlan" : {
			"stage" : "COLLSCAN",
			"filter" : {
				"tomato.meter" : {
					"$gt" : 85
				}
			},
			"direction" : "forward"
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
7 db.movieDetails.find({"tomato":{
		"meter" : 92,
		"image" : "certified",
		"rating" : 7.8,
		"reviews" : 200,
		"fresh" : 183,
		"consensus" : "Shaun of the Dead cleverly balances scares and witty satire, making for a bloody good zombie movie with loads of wit.",
		"userMeter" : 93,
		"userRating" : 3.9,
		"userReviews" : 494999
	}}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.movieDetails",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"tomato" : {
				"$eq" : {
					"meter" : 92,
					"image" : "certified",
					"rating" : 7.8,
					"reviews" : 200,
					"fresh" : 183,
					"consensus" : "Shaun of the Dead cleverly balances scares and witty satire, making for a bloody good zombie movie with loads of wit.",
					"userMeter" : 93,
					"userRating" : 3.9,
					"userReviews" : 494999
				}
			}
		},
		"winningPlan" : {
			"stage" : "FETCH",
			"inputStage" : {
				"stage" : "IXSCAN",
				"keyPattern" : {
					"tomato" : 1
				},
				"indexName" : "tomato_1",
				"isMultiKey" : false,
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 1,
				"direction" : "forward",
				"indexBounds" : {
					"tomato" : [
						"[{ meter: 92.0, image: \"certified\", rating: 7.8, reviews: 200.0, fresh: 183.0, consensus: \"Shaun of the Dead cleverly balances scares and witty satire, making for a bloody good zombie movie with loads of wit.\", userMeter: 93.0, userRating: 3.9, userReviews: 494999.0 }, { meter: 92.0, image: \"certified\", rating: 7.8, reviews: 200.0, fresh: 183.0, consensus: \"Shaun of the Dead cleverly balances scares and witty satire, making for a bloody good zombie movie with loads of wit.\", userMeter: 93.0, userRating: 3.9, userReviews: 494999.0 }]"
					]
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

8 db.movieDetails.createIndex({"tomato.meter":1})
9 db.movieDetails.find({"tomato.meter":{$gt:85}}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.movieDetails",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"tomato.meter" : {
				"$gt" : 85
			}
		},
		"winningPlan" : {
			"stage" : "FETCH",
			"inputStage" : {
				"stage" : "IXSCAN",
				"keyPattern" : {
					"tomato.meter" : 1
				},
				"indexName" : "tomato.meter_1",
				"isMultiKey" : false,
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 1,
				"direction" : "forward",
				"indexBounds" : {
					"tomato.meter" : [
						"(85.0, inf.0]"
					]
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
10 db.movieDetails.find({"tomato.reviews":{$gt:85}}).explain()
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "video.movieDetails",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"tomato.reviews" : {
				"$gt" : 85
			}
		},
		"winningPlan" : {
			"stage" : "COLLSCAN",
			"filter" : {
				"tomato.reviews" : {
					"$gt" : 85
				}
			},
			"direction" : "forward"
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

</pre>
<i>
<li>Query 2 creates an ascending index on the score field of the records collection</li>
<li>a value of 1 specifies an index that orders items in ascending order. A value of -1 specifies an index that orders items in descending order.</li>
<li>You can create indexes on fields within embedded documents, just as you can index top-level fields in documents. Indexes on embedded fields differ from indexes on embedded documents, which include the full content up to the maximum index size of the embedded document in the index. Instead, indexes on embedded fields allow you to use a “dot notation,” to introspect into embedded documents.</li>
<li>Query 3 operation creates an index on the location.state</li>
<li>You can also create indexes on embedded document as a whole. Query 4 creates an index on the location field as a whole</li>
<li>Query 6 sn a COLLSCAN since the index is on the embedded document, and not on any field of the document</li>
<li>Query 7 is an IXSCAN since it can use the index of embedded document.</li>
<li>Query 9 is an IXSCAN since now we have a embedded document field index that can be used</li>
<li>Query 10 is a COLLSCAN since the index is on field meter and not review of the tomato embedded document</li>
</i>


**Compound Indexes** - MongoDB supports compound indexes, where a single index structure holds references to multiple fields within a collection’s documents.

<pre>
-  db.collection.createIndex( { field1: type, field2: type2, ... } )

1. db.products.find({_id:1001})
{ "_id" : 1001, "item" : "Banana", "category" : [ "food", "produce", "grocery" ], "location" : "4th Street Store", "stock" : 4, "type" : "cases" }

2. db.products.createIndex( { "item": 1, "stock": 1 } )
3. db.products.createIndex( { "stock": 1, "item": 1 } )
4. db.products.createIndex( { "stock": -1, "item": -1 } )
db.products.getIndexes()
[
	{
		"v" : 1,
		"key" : {
			"_id" : 1
		},
		"name" : "_id_",
		"ns" : "m101.products"
	},
	{
		"v" : 1,
		"key" : {
			"item" : 1,
			"stock" : 1
		},
		"name" : "item_1_stock_1",
		"ns" : "m101.products"
	},
	{
		"v" : 1,
		"key" : {
			"stock" : 1,
			"item" : 1
		},
		"name" : "stock_1_item_1",
		"ns" : "m101.products"
	},
	{
		"v" : 1,
		"key" : {
			"stock" : -1,
			"item" : -1
		},
		"name" : "stock_-1_item_-1",
		"ns" : "m101.products"
	}
]

5. db.products.find( { item: "Banana" } ).explain() [uses - "indexName" : "item_1_stock_1", since item is the 1st part]
6 . db.products.find( {stock: { $gt: 5 } } ).explain() [uses - "indexName" : "stock_1_item_1", since stock is the 1st part of the index] 
7. db.products.dropIndex("stock_-1_item_-1")
db.products.dropIndex("stock_1_item_1")
8 . db.products.find( {stock: { $gt: 5 } } ).explain() [uses - COLLSCAN, since no index left which has stock as its 1st part]

</pre>
<i>
<li>The order of the fields listed in a compound index is important. Notice that Query 2,3,4 created separate indexes on the collection</li>
</i>


**Multikey Indexes** - To index a field that holds an array value, MongoDB creates an index key for each element in the array. These multikey indexes support efficient queries against array fields. Multikey indexes can be constructed over arrays that hold both scalar values (e.g. strings, numbers) and nested documents. MongoDB automatically creates a multikey index if any indexed field is an array; you do not need to explicitly specify the multikey type.

- <b>For a compound multikey index, each indexed document can have at most one indexed field whose value is an array. As such, you cannot create a compound multikey index if more than one to-be-indexed field of a document is an array. Or, if a compound multikey index already exists, you cannot insert a document that would violate this restriction.<b>

- You cannot specify a multikey index as the shard key index. However, if the shard key index is a prefix of a compound index, the compound index is allowed to become a compound multikey index if one of the other keys (i.e. keys that are not part of the shard key) indexes an array. Compound multikey indexes can have an impact on performance.

- Hashed indexes cannot be multikey.
- A multikey index cannot support a covered query.<b>

<pre>
1. db.inventory1.find()
{ "_id" : 5, "type" : "food", "item" : "aaa", "ratings" : [ 5, 8, 9 ] } 
{ "_id" : 6, "type" : "food", "item" : "bbb", "ratings" : [ 5, 9 ] }
{ "_id" : 7, "type" : "food", "item" : "ccc", "ratings" : [ 9, 5, 8 ] }
{ "_id" : 8, "type" : "food", "item" : "ddd", "ratings" : [ 9, 5 ] }
{ "_id" : 9, "type" : "food", "item" : "eee", "ratings" : [ 5, 9, 5 ] }

2. db.inventory1.find( { ratings: [ 5, 9 ] } ).explain() [COLLSCAN]
3. db.inventory1.createIndex( { ratings: 1 } ) 
4. db.inventory1.find()
{ "_id" : 5, "type" : "food", "item" : "aaa", "ratings" : [ 5, 8, 9 ] }  
{ "_id" : 6, "type" : "food", "item" : "bbb", "ratings" : [ 5, 9 ] }
{ "_id" : 7, "type" : "food", "item" : "ccc", "ratings" : [ 9, 5, 8 ] }
{ "_id" : 8, "type" : "food", "item" : "ddd", "ratings" : [ 9, 5 ] }
{ "_id" : 9, "type" : "food", "item" : "eee", "ratings" : [ 5, 9, 5 ] }
[Index 5 points to document with _id 5,6,7,8 and 9] [Index 8  points to documents with _id 5 and 7] [Index 9 points to document with _id 5,6,7,8,9]
5. db.inventory1.find( { ratings: [ 5, 9 ] } ).explain() ["stage" : "IXSCAN" - "indexName" : "ratings_1"]
6. db.inventory1.find( { ratings: [ 9,5,8 ] } ).explain() [try it]

db.inventory1.find({$and:[{ratings:{ $elemMatch:{$eq: 5}}},{item:{$gt:"ccc"}}]}).explain() [Index scan using ratings index]
db.inventory1.find({ratings:{ $elemMatch:{$eq: 5}}}).sort({item:1}).explain() [Index scan but with in memory scan]
db.inventory1.createIndex( { item: 1 } ) 
db.inventory1.find({ratings:{ $elemMatch:{$eq: 5}}}).sort({item:1}).explain() [???????]
db.inventory1.createIndex( { ratings: 1, item: 1 } ) 
db.inventory1.find({ratings:{ $elemMatch:{$eq: 5}}}).sort({item:1}).explain() [Winning plan uses the multikey compound index]


7. db.inventory2.find().pretty()
{
	"_id" : 1,
	"item" : "abc",
	"stock" : [
		{
			"size" : "S",
			"color" : "red",
			"quantity" : 25
		},
		{
			"size" : "S",
			"color" : "blue",
			"quantity" : 10
		},
		{
			"size" : "M",
			"color" : "blue",
			"quantity" : 50
		}
	]
}
{
	"_id" : 2,
	"item" : "def",
	"stock" : [
		{
			"size" : "S",
			"color" : "blue",
			"quantity" : 20
		},
		{
			"size" : "M",
			"color" : "blue",
			"quantity" : 5
		},
		{
			"size" : "M",
			"color" : "black",
			"quantity" : 10
		},
		{
			"size" : "L",
			"color" : "red",
			"quantity" : 2
		}
	]
}
{
	"_id" : 3,
	"item" : "ijk",
	"stock" : [
		{
			"size" : "M",
			"color" : "blue",
			"quantity" : 15
		},
		{
			"size" : "L",
			"color" : "blue",
			"quantity" : 100
		},
		{
			"size" : "L",
			"color" : "red",
			"quantity" : 25
		}
	]
}
8. db.inventory2.createIndex( { "stock.size": 1, "stock.quantity": 1 } )
9. db.inventory2.find( { "stock.size": "M" } ).explain() [see this - IXSCAN]
10. db.inventory2.find( { "stock.size": "S", "stock.quantity": { $gt: 20 } } ).explain()  [see this - IXSCAN]
11. db.inventory2.find( {"stock.quantity": { $gt: 20 } } ).explain() [see this - COLLSCAN, because the index is defined as - stock.size_1_stock.quantity_1]
12. db.inventory2.find( { "stock.size": "M" } ).sort( { "stock.quantity": 1 } ).explain() [IXSCAN, no in memory sort]
db.inventory2.find( { "stock.size": "M" } ).sort( { "stock.color": 1 } ).explain() [IXSCAN, with in memory sort]
13. db.inventory2.find( ).sort( { "stock.size": 1, "stock.quantity": 1 } ).explain() [IXSCAN, no in memory sort]
</pre>
<i>
<li>In Query 5 - MongoDB can use the multikey index to find documents that have 5 at any position in the ratings array. 
["ratings" : ["[5.0, 5.0]","[[ 5.0, 9.0 ], [ 5.0, 9.0 ]]"]]. Then, MongoDB retrieves these documents and filters for documents whose ratings array equals the query array [ 5, 9 ].</li>
<li>The compound multikey index can support queries with predicates that include both indexed fields as well as predicates that include only the index prefix "stock.size". The compound multikey index can also support sort operations</li>
</i>

**Sorting with Indexes**
<b>
- If an ascending or a descending index is on a single field, the sort operation on the field can be in either direction.
- You can specify a sort on all the keys of the index or on a subset; however, the sort keys must be listed in the same order as they appear in the index. For example, an index key pattern { a: 1, b: 1 } can support a sort on { a: 1, b: 1 } but not on { b: 1, a: 1 }.
- For a query to use a compound index for a sort, the specified sort direction for all keys in the cursor.sort() document must match the index key pattern or match the inverse of the index key pattern. For example, an index key pattern { a: 1, b: -1 } can support a sort on { a: 1, b: -1 } and { a: -1, b: 1 } but not on { a: -1, b: -1 } or {a: 1, b: 1}.
- An index can support sort operations on a non-prefix subset of the index key pattern. To do so, the query must include equality conditions on all the prefix keys that precede the sort keys. </b>

A collection data has the following index:{ a: 1, b: 1, c: 1, d: 1 }

The following operations can use the index to get the sort order:

- db.data.find( { a: 5 } ).sort( { b: 1, c: 1 } ) 	{ a: 1 , b: 1, c: 1 }
- db.data.find( { b: 3, a: 4 } ).sort( { c: 1 } ) 	{ a: 1, b: 1, c: 1 }
- db.data.find( { a: 5, b: { $lt: 3} } ).sort( { b: 1 } ) 	{ a: 1, b: 1 }

<b>As the last operation shows, only the index fields preceding the sort subset must have the equality conditions in the query document; the other index fields may specify other conditions. If the query does not specify an equality condition on an index prefix that precedes or overlaps with the sort specification, the operation will not efficiently use the index. </b>

<pre>
drop all indexes on bar collection.
db.bar.createIndex({ a: 1 , b: 1, c: 1 })
db.bar.find( { a: 5 } ).sort( { b: 1, c: 1 } ).explain() [IXSCAN NO IN memory sort]
db.bar.find( { b: 3, a: 4 } ).sort( { c: 1 } ).explain() [IXSCAN NO IN memory sort - since both a and b have equality]
db.bar.find( { a: 5, b: { $lt: 3} } ).sort( { b: 1 } ).explain() [IXSCAN NO IN memory sort - since a has equality]
db.bar.find( { a: { $lt: 3} , b: { $lt: 3} } ).sort( { b: 1 } ).explain() [IXSCAN but in memory sort since 'a' does not have equality]
db.bar.find( { a: { $lt: 3} , b:3 } ).sort( { c: 1 } ).explain() [IXSCAN but in memory sort since 'a' does not have 
equality]
db.bar.find( { a: 5, b: { $lt: 3} } ).sort( { c: 1 } ).explain() [IXSCAN but in memory sort since 'b' does not have 
equality]
</pre>

**The .explain() Methods**
- **cursor.explain(verbosity)** - Provides information on the query plan for the db.collection.find() method.
- verbose: 
       * queryPlanner - Default mode - MongoDB runs the query optimizer to choose the winning plan for the operation under evaluation. cursor.explain() returns the queryPlanner information for the evaluated method.
       * executionStats - MongoDB runs the query optimizer to choose the winning plan, executes the winning plan to completion, and returns statistics describing the execution of the winning plan.
       * allPlansExecution - MongoDB runs the query optimizer to choose the winning plan and executes the winning plan to completion. In "allPlansExecution" mode, MongoDB returns statistics describing the execution of the winning plan as well as statistics for the other candidate plans captured during plan selection.

- **db.collection.explain(verbosity)**
       * Returns information on the query plan for the following operations: aggregate(); count(); distinct(); find(); group(); remove(); and update() methods. The second choice is introduced because some methods like count, do not return a cursor.
- The explain() method in any case does not actually commit a data modification query
- **Explain Results**

Stages are descriptive of the operation; e.g.

    COLLSCAN for a collection scan
    IXSCAN for scanning index keys
    FETCH for retrieving documents
    SHARD_MERGE for merging results from shard

<pre>
- create a collection as below:
for ( i = 0; i < 100; i++) {
  for ( j = 0; j < 100; j++) {
    x=[];
    for ( k = 0; k < 100; k++) {
      x.push({a:i,b:j,c:k,_id:(100*100*i+100*j+k)});
    }
    db.example.insert(x);
  }
}

1. db.example.count()
1000000

2. db.example.find({a:1})
3. db.example.find({a:1,b:2})
4. db.example.createIndex({a:1,b:1}) [create index on a and b]
5. db.example.createIndex({b:1}) [create index just on b]
6. db.example.getIndexes() [see this]
7. var exp = db.example.explain()
8. exp.help() [see this]
9. exp.count() [see this]
10. exp.find({a:12,b:88}).sort({b:1}) [see this and focus on winningPlan- stage,keyPattern,indexName,direction]
11. exp.find({a:12,b:88}).sort({b:-1}) [see this and focus on winningPlan- stage,keyPattern,indexName,direction]
12. same as 10 would be db.example.find({a:12,b:88}).sort({b:1}).explain()
13. exp.find({c:200}) [uses COLLSCAN since no index on c]
14. var exp = db.example.explain("executionStats")
15. exp.find({a:12,b:88}).sort({b:1}) [see this and focus on executionStats- nReturned,executionTimeMillis,totalKeysExamined,totalDocsExamined]
16. db.example.dropIndex({a:1,b:1})
17. exp.find({a:12,b:88}).sort({b:1}) [see this and focus on executionStats- nReturned,executionTimeMillis,totalKeysExamined,totalDocsExamined]
18. db.example.dropIndex({b:1})
19. exp.find({a:12,b:88}).sort({b:1}) [see this and focus on executionStats- nReturned,executionTimeMillis,totalKeysExamined,totalDocsExamined] [Notice Index scan with no in memory sort]
20. db.example.createIndex({a:1,b:1})
21. db.example.createIndex({b:1})
23. var exp = db.example.explain("allPlansExecution")
24. repeat query from 15 to 19. [as soon as it sees that using the index b needs more reads(101), it ignores it since it knows it can use a_1_b_1 index, since in that case it needs only scan 100 documents.
</pre>

**Selecting an Index**
[Choosing an Index](https://university.mongodb.com/videos/y/JyQlxDc549c)

[Efficiency of Index Use](https://university.mongodb.com/videos/y/JJmIf0pn100)


**Covered Queries**
A covered query is a query that can be satisfied entirely using an index and does not have to examine any documents. An index covers a query when both of the following apply:

    all the fields in the query are part of an index, and
    all the fields returned in the results are in the same index.

An index cannot cover a query if:

- any of the indexed fields in any of the documents in the collection includes an array. If an indexed field is an array, the index becomes a multi-key index and cannot support a covered query.
- any of the indexed fields in the query predicate or returned in the projection are fields in embedded documents.

<pre>
1. db.example.find({a:12,b:88}).sort({b:1}).explain("executionStats") 
["nReturned" : 100,
		"executionTimeMillis" : 6,
		"totalKeysExamined" : 100,
		"totalDocsExamined" : 100,
]
2. db.example.find({a:12,b:88},{_id:0,a:1,b:1}).sort({b:1}).explain("executionStats") 
["nReturned" : 100,
		"executionTimeMillis" : 0,
		"totalKeysExamined" : 100,
		"totalDocsExamined" : 0,
]

</pre>
<i>The query 2 is a covered query since the "totalDocsExamined" is 0 and the entire query can be executed using indexes only. Notice everything including (search, sort and projection should have only indexed keys)</i>

**Indexing Strategies**
- The best indexes for your application must take a number of factors into account, including the kinds of queries you expect, the ratio of reads to writes, and the amount of free memory on your system.
- Generally, MongoDB only uses one index to fulfill most queries. <b>However, each clause of an $or query may use a different index, and starting in 2.6, MongoDB can use an intersection of multiple indexes.<b>

- *Create Indexes to Support Your Queries* - An index supports a query when the index contains all the fields scanned by the query. Creating indexes that supports queries results in greatly increased query performance.An index supports a query when the index contains all the fields scanned by the query. The query scans the index and not the collection. Creating indexes that support queries results in greatly increased query performance.

- *Use Indexes to Sort Query Results* - To support efficient queries, use the strategies here when you specify the sequential order and sort order of index fields. In MongoDB, sort operations can obtain the sort order by retrieving documents based on the ordering in an index. If the query planner cannot obtain the sort order from an index, it will sort the results in memory. Sort operations that use an index often have better performance than those that do not use an index. In addition, sort operations that do not use an index will abort when they use 32 megabytes of memory.If an ascending or a descending index is on a single field, the sort operation on the field can be in either direction.You can specify a sort on all the keys of the index or on a subset; however, the sort keys must be listed in the same order as they appear in the index. If the sort keys correspond to the index keys or an index prefix, MongoDB can use the index to sort the query results. A prefix of a compound index is a subset that consists of one or more keys at the start of the index key pattern.An index can support sort operations on a non-prefix subset of the index key pattern. To do so, the query must include equality conditions on all the prefix keys that precede the sort keys. Its best to avoid in-memory sorts.
- *Ensure Indexes Fit in RAM* - When your index fits in RAM, the system can avoid reading the index from disk and you get the fastest processing.
- *Create Queries that Ensure Selectivity* - Selectivity is the ability of a query to narrow results using the index. Selectivity allows MongoDB to use the index for a larger portion of the work associated with fulfilling the query.Selectivity is the ability of a query to narrow results using the index. Effective indexes are more selective and allow MongoDB to use the index for a larger portion of the work associated with fulfilling the query. To ensure selectivity, write queries that limit the number of possible documents with the indexed field. Write queries that are appropriately selective relative to your indexed data.
- *Optimize Query Performance* - 

              * Create Indexes to Support Queries
              * Limit the Number of Query Results to Reduce Network Demand, use .limit()
              * Use Projections to Return Only Necessary Data (Covered Query)
              * Use $hint to Select a Particular Index
              * Use the Increment Operator to Perform Operations Server-Side ($inc)


**Effect of Indexes on Write Performance**

Insert - Slower

Update - Situational - It will speed the find and if no key is modified, it might actually be faster, but if key is updated, it might be slower.

Delete - Situational - It will speed the find, however deletion of key might make it slower.

[Write Operation Performance](https://docs.mongodb.com/manual/core/write-performance/)

**Unique Indexes**
<pre>
db.collection.createIndex( <key and index type specification>, { unique: true } )

db.members.createIndex( { "user_id": 1 }, { unique: true } )

db.members.createIndex( { groupNumber: 1, lastname: 1, firstname: 1 }, { unique: true } )

1. db.collection.createIndex( { "a.b": 1 }, { unique: true } )
db.collection.insert( { a: [ { b: 5 }, { b: 5 } ] } )
</pre>
<i>
<li>MongoDB cannot create a unique index on the specified index field(s) if the collection already contains data that would violate the unique constraint for the index.
</li>
<li>(Query 1)The unique constraint applies to separate documents in the collection. That is, the unique index prevents separate documents from having the same value for the indexed key, but the index does not prevent a document from having multiple elements or embedded documents in an indexed array from having the same value. In the case of a single document with repeating values, the repeated value is inserted into the index only once.</li>

<li>If a document does not have a value for the indexed field in a unique index, the index will store a null value for this document. Because of the unique constraint, MongoDB will only permit one document that lacks the indexed field. If there is more than one document without a value for the indexed field or is missing the indexed field, the index build will fail with a duplicate key error.</li>
</i>
<br>

**Sparse Indexes**
- Sparse Index cannot be used for Sort.
- Sparse Index uses less space.
- Sparse indexes only contain entries for documents that have the indexed field, even if the index field contains a null value. The index skips over any document that is missing the indexed field. The index is “sparse” because it does not include all documents of a collection. By contrast, non-sparse indexes contain all documents in a collection, storing null values for those documents that do not contain the indexed field. If a sparse index would result in an incomplete result set for queries and sort operations, MongoDB will not use that index unless a hint() explicitly specifies the index.
-If a sparse index would result in an incomplete result set for queries and sort operations, MongoDB will not use that index unless a hint() explicitly specifies the index.
- Sparse compound indexes that only contain ascending/descending index keys will index a document as long as the document contains at least one of the keys.
- An index that is both sparse and unique prevents collection from having documents with duplicate values for a field but allows multiple documents that omit the key.

<pre>
db.addresses.createIndex( { "xmpp_id": 1 }, { sparse: true } )
</pre>

[Sparse Indexes](https://docs.mongodb.com/manual/core/index-sparse)

**TTL Indexes**
- TTL indexes are special single-field indexes that MongoDB can use to automatically remove documents from a collection after a certain amount of time or at a specific clock time. 
- db.eventlog.createIndex( { "lastModifiedDate": 1 }, { expireAfterSeconds: 3600 } )
- TTL indexes expire documents after the specified number of seconds has passed since the indexed field value; i.e. the expiration threshold is the indexed field value plus the specified number of seconds.
- TTL indexes expire documents after the specified number of seconds has passed since the indexed field value; i.e. the expiration threshold is the indexed field value plus the specified number of seconds. If the field is an array, and there are multiple date values in the index, MongoDB uses lowest (i.e. earliest) date value in the array to calculate the expiration threshold.
- A background thread in mongod reads the values in the index and removes expired documents from the collection.
-TTL indexes are a single-field indexes. Compound indexes do not support TTL and ignores the expireAfterSeconds option.
- The _id field does not support TTL indexes.
- You cannot create a TTL index on a capped collection because MongoDB cannot remove documents from a capped collection.
-If a non-TTL single-field index already exists for a field, you cannot create a TTL index on the same field since you cannot create indexes that have the same key specification and differ only by the options. To change a non-TTL single-field index to a TTL index, you must drop the index first and recreate with the expireAfterSeconds option.

- [TTL Indexes](https://docs.mongodb.com/manual/core/index-ttl)



**Background Index Creation**
- [Index Build Operations](https://docs.mongodb.com/manual/core/index-creation/)

**Regex on String Fields and Indexes** - **????***

**Text Indexes** 
- MongoDB provides text indexes to support text search queries on string content. Text indexes can include any field whose value is a string or an array of string elements.
- When creating a text index on multiple fields, you can also use the wildcard specifier ($**). With a wildcard text index, MongoDB indexes every field that contains string data for each document in the collection. 
-This index allows for text search on all fields with string content. Such an index can be useful with highly unstructured data if it is unclear which fields to include in the text index or for ad-hoc querying.
- [Text Search](https://university.mongodb.com/videos/y/UlleLqZQYVo)

<pre>
db.reviews.createIndex( { comments: "text" } )

db.reviews.createIndex(
   {
     subject: "text",
     comments: "text"
   }
 )

db.collection.createIndex( { "$**": "text" } )
db.movieDetails.createIndex({title:"text"})

db.movieDetails.find({$text:{$search: "Big Lebowski"}},{_id:0,title:1}).pretty()
{ "title" : "The Oogieloves in the Big Balloon Adventure" }
{ "title" : "Big Momma's House" }
{ "title" : "Big Trouble in Little China" }
{ "title" : "My Big Fat Greek Wedding" }
{ "title" : "Big Hero 6" }
{ "title" : "Pee-wee's Big Adventure" }
{ "title" : "Big Eyes" }
{ "title" : "The Big Trail" }
{ "title" : "Big Daddy Dad: Ride the Bus LP" }
{ "title" : "The Big Lebowski" }
{ "title" : "Ed, Edd n Eddy's Big Picture Show" }
{ "title" : "Big Fish" }
{ "title" : "Big Daddy" }
{ "title" : "The Big Sleep" }
{ "title" : "Big" }
</pre>

**[2d and 2dSphere Indexes](https://university.mongodb.com/videos/y/zoGcMsjGMo4)** - 


