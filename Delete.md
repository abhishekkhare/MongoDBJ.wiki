* Delete Methods
     * db.collection.remove() - Delete a single document or all documents that match a specified filter.
     * db.collection.deleteOne() - Delete at most a single document that match a specified filter even though multiple documents may match the specified filter.
     * db.collection.deleteMany() - Delete all documents that match a specified filter.
* **Note:** Delete operations do not drop indexes, even if deleting all documents from a collection.
* To remove all documents from a collection, pass an empty filter document {} to either the db.collection.deleteMany() or the db.collection.remove() method.
* **Note:** The query document is always required, even if it is empty {}. So db.collection.deleteMany() or db.collection.remove() is not valid, it should be db.collection.remove({}) or db.collection.deleteMany({}).
* To delete all documents that match a deletion criteria, pass a filter parameter to either db.collection.deleteMany() method or the db.collection.remove() method.
* `db.users3.deleteMany({status:"A"})` - removes all document that have status as "A".
* `db.users3.remove({status:"A"})` - removes all document that have status as "A".
* `db.users3.deleteOne({status:"A"})` - delete the first document where status is "A".
* `db.users.remove( { status: "A" }, 1)` - set to 1 to delete the first document where status is "A". The '1' here is boolean in the sense that it indicates to remove only one document, it does not indicate how many documents are to be removed, so `db.users.remove( { status: "A" }, 2)` would also remove just one document.



