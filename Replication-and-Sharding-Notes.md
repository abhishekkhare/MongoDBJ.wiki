<i><b>Write Concern</i></b>
WriteConcern -  is represented by w and j. 
- By default w=1 and j=false. [wait for write to be acknowledged, but not wait for journal to Sync] [fast but is vulnerable to server crashes - as data is not truly committed unless the journal is persisted]
- w=1,j=true. [slow but not vulnerable]
- w=0 [unacknowledged write, not recommended]
- w=1.j=1 guarantees the write is persisted to disk.



<i><b>Replication</i></b>
- Provides fault tolerance and high availability.
- the minimum number of nodes is 3. 
- Replica set nodes::
         * Regular Node - Can be primary or secondary.
         * Arbiter node has not data, but used only for election.
         * Delayed Regular node - mostly used as disaster recovery node, can participate in election for voting, has delayed data, but cannot become primary as it always has priority = 0.
         * Hidden Node - often used for Analytics, cannot become primary as priority = 0, can participate in election.

 - If both read/write go to the primary, you will get high consistency.
-  If reads goes to secondaries, then we have possibilities of reading inconsistent data. This is because write to secondary from Primary is Asynchronous.
- rs.slaveOk() - This allows the current connection to allow read operations to run on secondary members.
- rs.status() - This output reflects the current status of the replica set, using data derived from the heartbeat packets sent by the other members of the replica set.
- rs.initiate() - Initiates a replica set. Optionally, the method can take an argument in the form of a document that holds the configuration of a replica set.
- Oplog 

<i><b></i></b>

<i><b></i></b>

<i><b></i></b>


