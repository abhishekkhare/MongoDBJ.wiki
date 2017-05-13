### Drop a collection
### Build a query that deletes only the documents you want it to

- **db.collection.drop()** - takes no arguments and will produce an error if called with any arguments.
Returns:	
true when successfully drops a collection.
false when collection to drop does not exist.

- **db.collection.remove()** - Removes documents from a collection. To remove the first document that match a deletion criteria, call the remove method with the query criteria and the justOne parameter set to true or 1.

<pre>
db.collection.remove(
   <query>,
   {
     justOne: <boolean>,
     writeConcern: <document>,
     collation: <document>
   }
)

1. db.products.remove( { qty: { $gt: 20 } }, true )
2. db.products.remove( { qty: { $gt: 20 } } )
3. db.bios.remove( { } ) [removes all documents from the collection]
</pre>

- You cannot use the remove() method with a capped collection
- All remove() operations for a sharded collection must include the shard key or the _id field in the query specification. remove() operations without the shard key or the _id field return an error.
- Specify the justOne option to limit the operation to removing a single document. To delete a single document sorted by a specified order, use the findAndModify() method.

[db.collection.remove()](https://docs.mongodb.com/manual/reference/method/db.collection.remove/)