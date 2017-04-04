### How to list available databases/collections in the mongo shell
- **db** : gives the current database being used
- **show dbs or show databases**: Print a list of all databases on the server.
- **show collections**: Print a list of all collections for current database

### How to switch to a particular database context
- **use <db>** : Switch current database to <db> . The mongo shell variable db is set to the current database. Example use m101, use myNewDatabase.


### How to write JavaScript code to create sample data and for other simple tasks
- TODO

### How to print output using the "print" function
- print() to print without formatting. Say print("Hello") in mongo Shell will print the text "Hello"
- print(tojson(<obj>)) - to print with JSON formatting and equivalent to printjson().
- printjson() to print with JSON formatting and equivalent to print(tojson(<obj>))

- Example:
var myCar = new Object();
myCar.make = 'Ford';
myCar.model = 'Mustang';
myCar.year = 1969;
print(myCar) => [object Object]
print(tojson(myCar)) => { "make" : "Ford", "model" : "Mustang", "year" : 1969 }

### Administrative commands available in the Mongo shell
- **db.getCollectionNames()**: Get the list of all collections in the current database.
- **db.dropDatabase()**: Drops the current database.
- **db.repairDatabase()**: Repair and compact the current database. This operation can be very slow on large databases.

