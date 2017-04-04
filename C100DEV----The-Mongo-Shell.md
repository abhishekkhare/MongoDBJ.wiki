### How to list available databases/collections in the mongo shell
- **db** : gives the current database being used
- **show dbs or show databases**: Print a list of all databases on the server.
- **show collections**: Print a list of all collections for current database

### How to switch to a particular database context
- **use <db>** : Switch current database to <db> . The mongo shell variable db is set to the current database. Example use m101, use myNewDatabase.


### How to write JavaScript code to create sample data and for other simple tasks
> var x = 5;

> print(x)

5
----------------------------------------------------------------
> x = 5

5

> print(x)

5
----------------------------------------------------------------
> Math.floor(3.5)

3

> Math.PI

3.141592653589793

> ISODate()

ISODate("2015-07-22T19:04:34.219Z")

> print("hello")

hello
----------------------------------------------------------------
> var x = 0

> while ( x < 5 ) { x++; print(x) }

1

2

3

4

5

> for (i=0; i<=3; i++) { print(i) }

0

1

2

3

> x = { a : 4, b : 3, c : 2 }

{ "a" : 4, "b" : 3, "c" : 2 }

> for (key in x) { print(key + ': ' + x[key]) }

a: 4

b: 3

c: 2

----------------------------------------------------------------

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


### Exercises
- Write a for loop that inserts one million documents in the mongo shell.

==> for (i=0; i<=1000000; i++) { print(i) }

- Create one collection with a field that contains the _id of documents in second collection. Perform a series of find operations that use the results of a query against the first collection to identify the _ids of documents to retrieve from the second collection.

=> TODO - do not understand the question
