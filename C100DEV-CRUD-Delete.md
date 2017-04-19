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