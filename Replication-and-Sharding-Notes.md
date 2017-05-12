<i><b>Write Concern</i></b>
WriteConcern -  is represented by w and j. 
- By default w=1 and j=false. [wait for write to be acknowledged, but not wait for journal to Sync] [fast but is vulnerable to server crashes - as data is not truly committed unless the journal is persisted]
- w=1,j=true. [slow but not vulnerable]
- w=0 [unacknowledged write, not recommended]
- w=1.j=1 guarantees the write is persisted to disk.
- In case of a replica set of 3

         * w=1 acknowledgement from primary

         * w=2 acknowledgement from primary and one secondary

         * w=3 acknowledgement from primary and two secondary

         * J=1 acknowledgement from primary journal, its only for primary.

         * wtimeout = how long you wait for acknowledgement from **secondaries**. Note wtimeout is for secondary and not primary.

         * These values can be set on Connection, Collection and Replica Set[safest].

         * w=majority - waits for majority of the nodes to have the write acknowledged. [safest].


<i><b>Replication</i></b>
- Provides fault tolerance and high availability.
- the minimum number of nodes is 3. 
- Replica set nodes::

         * Regular Node - Can be primary or secondary.

         * Arbiter node has not data, but used only for election.

         * Delayed Regular node - mostly used as disaster recovery node, can participate in election for voting, has delayed data, but cannot become primary as it always has priority = 0. "slaveDelay" : <seconds>

         * Hidden Node - often used for Analytics, cannot become primary as priority = 0, can participate in election. Hidden members may vote in replica set elections. If you stop a voting hidden member, ensure that the set has an active majority or the primary will step down. "hidden" : true
         * Non-voting members allow you to add additional members for read distribution beyond the maximum seven voting members. Use the following command sequence to set both their members[n].votes and members[n].priority values to 0.




 - If both read/write go to the primary, you will get high consistency.
-  If reads goes to secondaries, then we have possibilities of reading inconsistent data. This is because write to secondary from Primary is Asynchronous.
- rs.slaveOk() - This allows the current connection to allow read operations to run on secondary members.
- rs.status() - This output reflects the current status of the replica set, using data derived from the heartbeat packets sent by the other members of the replica set.
- rs.initiate() - Initiates a replica set. Optionally, the method can take an argument in the form of a document that holds the configuration of a replica set.
- Oplog 
- Replication supports mixed-mode storage engines. For examples, a mmapv1 primary and wiredTiger secondary.
- A copy of the oplog is kept on both the primary and secondary servers.
- The oplog is implemented as a capped collection.
- In case of Primary failover, it is possible to have writes in the primary that have not been propagated to the secondary. When this primary comes back as Secondary, it will realize that it has some writes that the new primary does not have[since the new primary is an old secondary]. The old primary will rollback the writes and log them into a separate file. These can then be applied manually.
- The above scenario can be avoided to a large extent by making your w=majority.

<i><b>Read Preference</i></b>
-  By default, read and writes go to the primary, this provides high consistency
- Read Preference are:

         * Primary - use primary always
         * Primary Preferred  - Primary preferred, but if not available use secondary.
         * Secondary - rotate my reads between secondaries, but not primary
         * Secondary Preferred - Secondary is preferred, but send it to primary if no secondary present.
         * nearest - send it to the nearest node based on ping time.

<i><b>Elections</i></b>

[Replica Set Elections](https://docs.mongodb.com/manual/core/replica-set-elections/)

[Replica Set Oplog](https://docs.mongodb.com/manual/core/replica-set-oplog/)

[Capped Collection](https://docs.mongodb.com/manual/core/capped-collections/)

[Write Concern](https://docs.mongodb.com/manual/reference/write-concern/)
<i><b>Other</i></b>

Answer

In some ways, this question goes a bit beyond the lecture. It discusses what can go wrong, particularly for a non-recommended deployment. That said, this list of answers includes things that people do try to implement from time to time, so we want to make sure you're aware of the dangers.

Answers:

Reading from a secondary prevents it from being promoted to primary.
False.
Reading from a secondary does not directly affect a secondary's ability to become primary, though if the reads caused it to lag on writes and fall behind on the oplog, that might make it ineligible until it is able to catch up. Here's a note on replication lag.
If the secondary hardware has insufficient memory to keep the read working set in memory, directing reads to it will likely slow it down.
True.
This could really go either way. If the secondary has excess capacity, beyond what it needs to take writes, then directing reads to it would cause it to work more, but perhaps it would still be able to keep up with the oplog. On the other hand, if the primary is taking writes faster than the secondary can keep up, then this scenario would definitely slow it down.
Generally, your secondary should be on the same hardware as your primary, so if that's the case, and your primary would be able to keep up with the reads, then this shouldn't be a problem. Of course, if your primary can handle both the read and write loads, then there's really no compelling reason to send the reads to the secondary.
If your write traffic is great enough, and your secondary is less powerful than the primary, you may overwhelm the secondary, which must process all the writes as well as the reads. Replication lag can result.
True.
This is a design anti-pattern that we sometimes see.
A similar anti-pattern occurs when reads are routed to the primary, but the secondary is underpowered and unable to handle the full read + write load. In this case, if the secondary becomes primary, it will be unable to fulfill its job.
You may not read what you previously wrote to MongoDB on a secondary because it will lag behind by some amount.
True.
This is pretty straightforward. Unless you are reading from the primary, the secondary will not necessarily have the most current version of the documents you need to read.
Whether this is a problem or not depends on your application's requirements and business concerns, so it goes a bit outside the scope of development.




One thing to remember is that the driver will check, upon attempting to write, whether or not its write concern is valid. It will error if, for example, w=4 but there are 3 data-bearing replica set members. This will happen quickly in both the Java and pymongo drivers. Reading with an invalid readPreference will take longer, but will also result in an error. Be aware, though, that this behavior can vary a little between drivers and between versions.

<i><b>Sharding</i></b>
- Config servers would have the metadata about how the data is sharded.

<i><b></i></b>
<i><b></i></b>
<i><b></i></b>

<i><b>Others</i></b>

I say that we use a range-based approach to distributing data across shards. That was right when this lecture was recorded but no longer. As of MongoDB 2.4, we also offer hash-based sharding, which offers a more even distribution of data as a function of shard key, at the expense of worse performance for range-based queries.

If you want to build a production system with two shards, each one a replica set with three nodes, how may mongod processes must you start? 

9 - 3 - Shard1, 3- Shard2 and 3- Config servers.

