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

->JSON is a collection of name/value pairs. In various languages, this is realized as an object, record, struct, dictionary, hash table, keyed list, or associative array. The top level has to be a dictionary. It supports  Arrays and Dictionaries [Objects,Strings and Numbers], It can also hold values a true, false and null.

->BSON , short for Bin­ary JSON, is a bin­ary-en­coded seri­al­iz­a­tion of JSON-like doc­u­ments. Like JSON, BSON sup­ports the em­bed­ding of doc­u­ments and ar­rays with­in oth­er doc­u­ments and ar­rays. BSON also con­tains ex­ten­sions that al­low rep­res­ent­a­tion of data types that are not part of the JSON spec. For ex­ample, BSON has a Date type and a BinData type.BSON is designed to be fast to transport and fast to decode. BSON was de­signed to have the fol­low­ing three char­ac­ter­ist­ics:

Lightweight: Keep­ing spa­tial over­head to a min­im­um is im­port­ant for any data rep­res­ent­a­tion format, es­pe­cially when used over the net­work.

Traversable: BSON is de­signed to be tra­versed eas­ily. This is a vi­tal prop­erty in its role as the primary data rep­res­ent­a­tion for Mon­goDB.

Efficient: En­cod­ing data to BSON and de­cod­ing from BSON can be per­formed very quickly in most lan­guages due to the use of C data types.


 

- The MongoDB data model at a high level
->Dynamic Schema without Compromising Data Governance - MongoDB documents can vary in structure.Fields can vary from document to document; there is no need to declare the structure of documents to the system – documents are self describing. If a new field needs to be added to a document then the field can be created without affecting all other documents in the system, without updating a central system catalog, and without taking the system offline.

->Document Validation - Dynamic schemas bring great agility, but it is also important that controls can be implemented to maintain data quality, especially if the database is shared by multiple applications.Users can enforce checks on document structure, data types, data ranges and the presence of mandatory fields.

- The MongoDB query model at a high level

->Idiomatic Drivers - One fundamental difference with relational databases is that the MongoDB query model is implemented as methods or functions within the API of a specific programming language, as opposed to a completely separate language like SQL. This, coupled with the affinity between MongoDB’s JSON document model and the data structures used in object-oriented programming, makes integration with applications simple. 

->Querying and Visualizing Data - MongoDB is not limited to simple Key-Value operations. Developers can build rich applications using complex queries, aggregations and secondary indexes that unlock the value in structured, semi-structured and unstructured data. A key element of this flexibility is MongoDB's support for many types of queries. A query may return a document, a subset of specific fields within the document or complex. 

->Indexing - Indexes are a crucial mechanism for optimizing system performance and scalability while providing flexible access to the data. Like most database management systems, while indexes will improve the performance of some operations by orders of magnitude, they incur associated overhead in write operations, disk usage, and memory consumption. By default, the WiredTiger storage engine compresses indexes in RAM, freeing up more of the working set for documents.

- Data consistency and availability in MongoDB

-> Transaction Model & Configurable Write Availability -  MongoDB is ACID compliant at the document level. One or more fields may be written in a single operation, including updates to multiple sub-documents and elements of an array. The ACID guarantees provided by MongoDB ensures complete isolation as a document is updated; any errors cause the operation to roll back and clients receive a consistent view of the document. MongoDB also allows users to specify write availability in the system using an option called the write concern. The default write concern acknowledges writes from the application, allowing the client to catch network exceptions and duplicate key errors. Developers can use MongoDB's Write Concerns to configure operations to commit to the application only after specific policies have been fulfilled – for example only after the operation has been flushed to the journal on disk.

->Availability - Replication - MongoDB maintains multiple copies of data called replica sets using native replication. A replica set is a fully self-healing shard that helps prevent database downtime and can be used to scale read operations. Replica failover is fully automated, eliminating the need for administrators to intervene manually. A replica set consists of multiple replicas. At any given time one member acts as the primary replica set member and the other members act as secondary replica set members. MongoDB is strongly consistent by default: reads and writes are issued to a primary copy of the data. If the primary member fails for any reason (e.g., hardware failure, network partition) one of the secondary members is automatically elected to primary, typically within several seconds.

- MongoDB and Relational Databases
->MongoDB does not support JOINS. MongoDB does not support Transactions. Since MongoDB updates a single document atomically, it does not need to support transactions for multiple table updates, as required by RDBMS. It does not need to support transactions across multiple collections.

-> Table <==>Collection, Row<==>Document, Column<==>Field and Joins<==>Embedded documents, linking

### REPLICATION
- Redundancy and High Availability - Automatic Failover. 
- Data Safety - Durability - Disaster Recoveries.
- Replication is Asynchronous. 
- Single Primary and multiple secondary.

[Replication](https://docs.mongodb.com/manual/replication/)

[Replica Set Members](https://docs.mongodb.com/manual/core/replica-set-members/)

[Delayed Replica Set Members](https://docs.mongodb.com/manual/core/replica-set-delayed-member/)

[Hidden Replica Set Members](https://docs.mongodb.com/manual/core/replica-set-hidden-member/)

[Configure Non-Voting Replica Set Member](https://docs.mongodb.com/manual/tutorial/configure-a-non-voting-replica-set-member/)

[Replica Set Elections](https://docs.mongodb.com/manual/core/replica-set-elections/)

[Rollbacks During Replica Set Failover](https://docs.mongodb.com/manual/core/replica-set-rollbacks/)

[Reconfigure a Replica Set with Unavailable Members](https://docs.mongodb.com/manual/tutorial/reconfigure-replica-set-with-unavailable-members/)

rs.initiate(configuration) - Initiates a replica set. Optionally, the method can take an argument in the form of a document that holds the configuration of a replica set.

rs.add() - Adds a member to a replica set. To run the method, you must connect to the primary of the replica set.

rs.remove(hostname) - Removes the member described by the hostname parameter from the current replica set. This function will disconnect the shell briefly and forces a reconnection as the replica set renegotiates which member will be primary. As a result, the shell will display an error even if this command succeeds.

rs.reconfig(configuration, force)
Reconfigures an existing replica set, overwriting the existing replica set configuration. To run the method, you must connect to the primary of the replica set.
configuration	document	A document that specifies the configuration of a replica set.
force	document	Optional. If set as { force: true }, this forces the replica set to accept the new configuration even if a majority of the members are not accessible. Use with caution, as this can lead to rollback situations.

[Replica Set Oplog](https://docs.mongodb.com/manual/core/replica-set-oplog/)

[Capped Collections](https://docs.mongodb.com/manual/core/capped-collections/)

Idempotent - The quality of an operation to produce the same result given the same input, whether run once or run multiple times.

- Read Preference Reference

        * primary	- Default mode -  All operations read from the current replica set primary.
        * primaryPreferred - In most situations, operations read from the primary but if it is unavailable, operations read from secondary members.
        * secondary - All operations read from the secondary members of the replica set.
        * secondaryPreferred - In most situations, operations read from secondary members but if no secondary members are available, operations read from the primary.
        * nearest	- Operations read from member of the replica set with the least network latency, irrespective of the member’s type.

- [Write Concern](https://docs.mongodb.com/manual/reference/write-concern/)


- [Sharding](https://docs.mongodb.com/manual/sharding/)

- The shard key consists of an immutable field or fields that exist in every document in the target collection. You choose the shard key when sharding a collection. The choice of shard key cannot be changed after sharding. A sharded collection can have only one shard key. To shard a non-empty collection, the collection must have an index that starts with the shard key. For empty collections, MongoDB creates the index if the collection does not already have an appropriate index for the specified shard key. You cannot change the shard key after sharding, nor can you unshard a sharded collection. If queries do not include the shard key or the prefix of a compound shard key, mongos performs a broadcast operation, querying all shards in the sharded cluster. These scatter/gather queries can be long running operations. A database can have a mixture of sharded and unsharded collections. Sharded collections are partitioned and distributed across the shards in the cluster. Unsharded collections are stored on a primary shard. Each database has its own primary shard. You must connect to a mongos router to interact with any collection in the sharded cluster. This includes sharded and unsharded collections. Clients should never connect to a single shard in order to perform read or write operations. 

-[Shard Keys](https://docs.mongodb.com/manual/core/sharding-shard-key/)

- [Enforce Unique Keys for Sharded Collections](https://docs.mongodb.com/v2.6/tutorial/enforce-unique-keys-for-sharded-collections/)

- Chunks - A contiguous range of shard key values within a particular shard. Chunk ranges are inclusive of the lower boundary and exclusive of the upper boundary. MongoDB splits chunks when they grow beyond the configured chunk size, which by default is 64 megabytes. MongoDB migrates chunks when a shard contains too many chunks of a collection relative to other shards.

- [Data Partitioning with Chunks](https://docs.mongodb.com/manual/core/sharding-data-partitioning/)

- [Sharded Cluster Balancer](https://docs.mongodb.com/master/core/sharding-balancer-administration/)

- [Config Servers](https://docs.mongodb.com/manual/core/sharded-cluster-config-servers/)