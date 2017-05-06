### Philosophy and Features

In the Philosophy and Features section on the exam, we will verify that you understand the following:

- The key features of MongoDB and what functionality they provide

MongoDB is an open-source document database that provides high performance, high availability, and automatic scaling.
A record in MongoDB is a document, which is a data structure composed of field and value pairs. MongoDB documents are similar to JSON objects. The values of fields may include other documents, arrays, and arrays of documents.
Documents (i.e. objects) correspond to native data types in many programming languages.

->Embedded documents and arrays reduce need for expensive joins.

->Dynamic schema supports fluent polymorphism.

->High Performance - MongoDB provides high performance data persistence. In particular,Support for embedded data models reduces I/O activity on database system. Indexes support faster queries and can include keys from embedded documents and arrays.

->Rich Query Language - MongoDB supports a rich query language to support read and write operations (CRUD) as well as: Data Aggregation, Text Search and Geospatial Queries.

->High Availability - MongoDB’s replication facility, called replica set, provides: automatic failover and
data redundancy. A replica set is a group of MongoDB servers that maintain the same data set, providing redundancy and increasing data availability.

->Horizontal Scalability - MongoDB provides horizontal scalability as part of its core functionality: Sharding distributes data across a cluster of machines. In a balanced cluster, MongoDB directs reads and writes covered by a zone only to those shards inside the zone. See the Zones manual page for more information.

->Support for Multiple Storage Engines- MongoDB supports multiple storage engines, such as: WiredTiger Storage Engine and MMAPv1 Storage Engine. In addition, MongoDB provides pluggable storage engine API that allows third parties to develop storage engines for MongoDB.

- Fundamentals of JSON and BSON

->JSON is a collection of name/value pairs. In various languages, this is realized as an object, record, struct, dictionary, hash table, keyed list, or associative array. The top level has to be a dictionary.
->BSON , short for Bin­ary JSON, is a bin­ary-en­coded seri­al­iz­a­tion of JSON-like doc­u­ments. Like JSON, BSON sup­ports the em­bed­ding of doc­u­ments and ar­rays with­in oth­er doc­u­ments and ar­rays. BSON also con­tains ex­ten­sions that al­low rep­res­ent­a­tion of data types that are not part of the JSON spec. For ex­ample, BSON has a Date type and a BinData type.BSON is designed to be fast to transport and fast to decode. BSON was de­signed to have the fol­low­ing three char­ac­ter­ist­ics:

Lightweight: Keep­ing spa­tial over­head to a min­im­um is im­port­ant for any data rep­res­ent­a­tion format, es­pe­cially when used over the net­work.

Traversable: BSON is de­signed to be tra­versed eas­ily. This is a vi­tal prop­erty in its role as the primary data rep­res­ent­a­tion for Mon­goDB.

Efficient: En­cod­ing data to BSON and de­cod­ing from BSON can be per­formed very quickly in most lan­guages due to the use of C data types.

- The MongoDB data model at a high level
->Dynamic Schema without Compromising Data Governance - MongoDB documents can vary in structure.Fields can vary from document to document; there is no need to declare the structure of documents to the system – documents are self describing. If a new field needs to be added to a document then the field can be created without affecting all other documents in the system, without updating a central system catalog, and without taking the system offline.

->Document Validation - Dynamic schemas bring great agility, but it is also important that controls can be implemented to maintain data quality, especially if the database is shared by multiple applications.Users can enforce checks on document structure, data types, data ranges and the presence of mandatory fields.

- The MongoDB query model at a high level

->
- Data consistency and availability in MongoDB