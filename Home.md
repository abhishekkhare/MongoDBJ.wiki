# Welcome to the MongoDBJ wiki!

Hi folks, if you are reading this, you might be interested in learning about MongoDB and its Java driver. These are few of my notes I made while preparing for the MongoDB CDEV100 certification. If you want to or plan to appear for this certification, best of luck.

Before you do decide to appear for this certification, I would highly recommend you to register for the M101J Developers course, that should be an excellent starting point.

### What is MongoDB ###
+ Its a document-oriented database.
+ Data is stored in the Database in JSON format.
+ MongoDB is good for scaling out through its Sharding feature.
+ MongoDB provides following features:
    * Indexing
    * Aggregation 
    * Time-to-Live Collections and Fixed-Size Collections
    * File Storage
+ MongoDB does not provide support for RDBMS JOINS and complex multirow transactions.
+ MongoDB stores data in the form of BSON or Binary JSON. The drivers send/receive data to/from MongoDB in BSON format.
+ A MongoDB instance can have multiple DB's(schema's RDBMS). Each DB can have multiple Collections(tables RDBMS). Each collection stores multiple documents(rows of data RDBMS).


### Some Userfull MongoDB Commands ####
+ **mongorestore** - The mongorestore program writes data from a binary database dump created by mongodump to a MongoDB instance. e.g. mongorestore dump
+ **db.(collection name).drop()** - drops the collection entirely.
+ **show collections** - Lists all the collections in the database.
+ **show databases** - Lists all the databases in the MongoDB instance.
+ **use (database name)** - Changes the currently selected database.
+ **db.dropDatabase()** - Drops the database, however it should be noted that it drops the current database that is being used.
+ **mongoexport --db (db name) --collection (collection name) --out (output file name)** - It is used to export data froma MongoDB instance. e.g. mongoexport --db m101 --collection boxOffice --out boxOffice.json

 

