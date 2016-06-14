## Map Reduce - computational pattern
In map reduce all of the computation is performed in two functions 

1. Map
2. Reduce

We are going to try to keep the data where it is and try to move the compute
to where the data is

everything is modeled as a k,v pair
(k,v) -> |mapper| -> [(k,v), (k,v), (k,v)] -> shuffle (done by hadoop) -> (k, [v,v,v,v]) -> |reducer| -> [(k,v), (k,v),...]

shuffle phase is going to collect the values of all the keys and collect them in one place
Reducer will take the output of shuffle phase and performes some operatino like aggregation

Some times one map-reduce cycle is not enough
eg: lets say we have an input file which has lot of text.
Mappper is going to take this text, tokenize it and emit key, value pairs

* Here in word count, we want to count the number of times weve seen the terms.
* We are going to consider this in a functional way. I look at a word and i count it once.
* so here all the mappers do is a dumb work of looking at one word and telling that it saw the word once.
* This also means we can parallelize this process

Now shuffle phase will group them into machines where further processing is going to be done.
and reducer gets the list of values for a given key and reducer does its aggregation.

## Hadoop:
* Implementation of map reduce. (Map Reduce API)
* It does job management of the workload for you. (Map reduce job management)
* it also contains distributed file system (HDFS)
* Provides interface to write mapping and reduce functions.

## HDFS:
* Stores files and directories
* Metadata managed by a replicated Master (Name Node in v1. Yarn v2- Resource Manager)
* Files are stored in large immutable replicated blocks (128M recommended) - replicated

## Spark:
* Scatter/gather paradigm (similar to Mapreduce)
* More generalized data model (RDD)
* More generalized programming model (transform/action) - has set of transformation functions, we have more freedom to do many functions not just map and reduce
* Spark is also storage agnostic as opposed to Hadoop which expects to be run on HDFS
* Spark can also be run on a cassandra cluster (take the adhoc query limitations in a scalable db like cassandra and put spark and make it efficient for analytical queries )

Spark client - the one who wants to run a job 
* its going to create a spark context (Driver)  creates a job and hands it off to a cluster manager (can be yarn or cluster manager or mesos)
* This job consists of transformations and actions. this job is going to be launched close to the data.

* Inside worker node we have a jvm (executor process) - bunch of tasks run on this executor
* we also have cache inside each executor. key part of optimizing the performance of spark job.
* Worker node can have more than one executor but a single app only runs in one executor at a time.

* Data is organized into these structures called RDD. its just a box. 
* properties? its bigger than a computer (wont fit on one computer)
* RDD can be created initially from some input (some text file, log file, Cassandra table etc)
* RDD can also be outputs of a pure function (obtained by transforming some base RDD)
* RDD's are immutable. when we transform an RDD into something else we get a new RDD.
* RDD's are typed. they have typed key value data.
* RDD's are ordered. The things in RDD are sortable.
* RDD's are lazily evaluated. so when we create the transformations, there is going to be a graph created for these transformations
* This graph is going to be evaluated when theres an action.
* RDD's are also partitioned (hash function by default). Partitions are also pluggable 
* RDD is in essense a collection of data. Spark has no opinion on how this RDD is stored underneath.

transformations: eg: filter, flatMap, map, filterByKey

actions: eg: count, collect, reduce


##Storm:

* What hadoop and spark have common is they do things on batch of data.
* of-course spark also has spark streaming as well.
* Storm is designed for data in motion. i.e streaming data processing.
* Real time analysis of data 
* So we are like heres the data we gotta do something with it right away.

* Friendlier model than a Messaging system (put in a queue read off it etc.) - not super friendly
* Storm gives us Atleast once processing semantics.
* Its horizontal scalable and fault tolerant.
* Basically fast answers on massive data.( trending analysis, url reach analysis etc)

#### Programming model: 
* Stream - a sequence of tuples
* tuple - can be a row, record, collection of stuff.
* Spout - a source of streams (this is where the data originates )
* Bolt - that accepts a function on an input stream, produces one or more output streams (transforms)
* Topology = a whole graph of spots and bolts: a computational job 

* Lets say we get click stream data from mobile app events.
* This will be a Spout (lets call it clickstream)
* now there can be multiple bolts which process this clickstream data and do different transformations.
* This will be a computational graph .

#### Physical architecture:
* Nimbus (Master control node) - a central node which helps run our job. (central coordinator of the job)
* It uses zookeeper for distributed management.(Leader election when master is down)
* Supervisor - worker nodes which actually perform the work.
* Task- a thread of bolt or spout execution.
* Worker- a JVM process where all the computation happens and they run in supervisors

* so when bolt does its transformation, it emits the result into a different bolt.
* So which bolt will this go to ? we need to know the address.
* So we use a partitioning strategy. in storm its called stream grouping (hashing like mechanism)
* ofcourse the kind of groupoing is configurable
eg: Shuffle grouping random assignment . 

eg: Field grouping - mod hash of subset of tuple fields
eg: All grouping - send to every tasks

## Lambda architecture:

some times we need best of both worlds. i.e mix bath and event mode into one system
#### The problem
* High rate of events
* must store, must interpret (offline and realtime analysis)
* we need the wrong answer fast (with some tolerance )
* we need the right answer slow

we will have one input source from where data flows and we send it down:
1. long term storage (batch processing happens here. slow but accurate)
2. this same data also goes to real time system (may be temporary queing) but is done continuously (stream processing)
fast but not 100% accurate.

* Events are immutable. we dont' modify the record of an event once its happened.
* Batch and stream processing are functional . i.e transform these into other data

* Now the processed data of real time system will be deposited into some kind of store (may be Nosql store)

* Why is it called Lambda? not cause of the shape looking like Y sideways
* because of the lambda calculus 
* because these are the functional transformations performed on immutable data

## Synchronization:
* The concept of 'Now' is problematic in a distributed system.
* what happens when there are 3 writes that come into the distributed system nodes
in different order? 
estimating times?
  strategies: last write wins . okay. but we need to have good idea of the time
  we could for eg put a gps in every server.
  There is also network time protocol. 

## Distributed Consensus
* we want agreement between processes
* processes are concurrent, asycnhronous and failure prone
* must meet four requirements

1. our process must terminate - eventually decide on a value
2. validity: if all process propose a value then all processes decide that same value
3. integrity: if a processes decides a value then that value must been proposed by another process
4. Agreement: all processes must agree on the same value;

* How paxos protocol meets these requiremnts (Leslie lamport)
* Deterministic fault tolerant consensus protocol 
* used when replicating durable mutable state
* guarantees a consistent result

#### Paxos read:

a client and some number of nodes
|client| {|node| |node| |node|}

client asks something and all nodes send same read value. client is happy and accepts it

if each client tells something else, then its a failure case


#### Paxos write (Happy path)
#### Stage 1 : Prepare phase

1. node 1 prepares a  write value(instructed to write a value) (this node is called proposer)
2. node 1 forwards the value to other nodes with a sequence number tagged to the value
#### Stage2: promise phase:

* other nodes are going to be acting as acceptors. 
* They accept the value if the sequence number is highest they've seen for the value
* They send back the sequence number to the proposer along with value they promise to write.
* The promise means the acceptors are promising they are not going to take anything less than the sequence number they sent back to proposer

#### Stage 3: Accept request 
* The node 1 (propser) only needs a majority accepts.
* Now proposer sends this again to all acceptors. (acceptor checks one more time to check nobody got in one more time.)

* Lets say propser (node 1) is on sequence 5.
* But Acceptor (node 3) has got a request for sequence number 8 from some other proposer.
* So now when this whole thing happens this acceptor (node 3) tells this to proposer (node1).
* proposer (node1) now will change its mind and tell all acceptors to accept sequence number 8 .

Other similar protocols:
Raft - easier than paxos
BlockChain - like paxos but works when people are lying to you.

#### uses:
Lightweight transactions in cassandra
INSERT .. IF NOT EXISTS 
* clustrix transactions - commerical product ; scalable relation db
* BigTable's has a distributed lock manager called chubby uses paxos for distributed transactions
* In general if you have paxos api you can use it for leader election.


## Messaging
* Means loosely coupling subsystems by message passing.
* Messages are consumed by subscribers
* Created by one or more producers
* Organized into topics
* Producers put messages into topics
* Consumers pull the messages out of topics
* The individual hosts that do message processing are called brokers.
(you hand over message to broker- ask broker for a message)
* Message queue is not durable like database(exteremly primitive datamodel of a queue. persisted for just a lil bit)

####Challenges? at scale?
* what if topic gets too big for one computer.
its supposed to preserve order in a queue. now we have more machines how do we maintain order?
Suddenly we have all problems of a distributed database.
* what if one computer is not reliable enough? nodes fail right. so>>?>>??>?>
* How strongly can we gurantee delivery?

## Apache Kafka
Doing message at scale using distributed systems

Kafka is a distributed message queue
* horizontally scalable, fault tolerant
* Durable, replicates data across nodes, maintains order
* Pretty fast
 (built for speed. 100 mbs reads and writes/second)
  Thousands of clients

#### Definitions:

*Message* - immutable array of bytes
*Topic* - a feed of messages
*Producer* - a process which publishes messages to a topic
*Consumer* - a single thread process that subscribes to a topic
*Broker* - one of the servers that comprimises a cluster

#### Problem statement:
* we have a lot of messages coming into a topic. - too big for one machine
* Kafka does same thing liek distributed storage.
* We partition the topic onto different computers
* Every message written to a topic gets partitioned in the api and its sent to that node
(uses key and partitioner to figure out the parition)

Node 1(Partition 1): 0|1
Node 2(Partition 2): 0|1
Node 3(Partition 3): 0|1|2|3

#### Trade off on global ordering:
* consumers attached to a partition gets the messages in that order.
* We cant have global ordering of the messages.
* Topic gets partitioned and within partition we expect ordering to work.

* this is a scaling strategy. Done in producer by a pluggable class
and a message key. 
* we can expect related things to come in certain order 
by partitioning them intelligently. (per partition ordering )

#### Zookeeper into the picture
* Kafka uses zookeeper.
* Producers use it to find partitions and replication information how to make sure replication works right
* Consumers use it to track current index. (consumers can request the next message by the index. consumers might be reading slowly.)
* who keeps tracks of the next message per partition per consumer? *its zoo keeper*.

#### Replication:
* brokers can fail. we want persistence so we are going to replicate.
* configurable in-sync replica sets
* one leader, n-1 followers
* only the leader communicates with the clients
* when the leader fails a new leader is elected.

* Note when a leader goes down , message currently about to be precessed , its replication might not happen before new leader comes online
* So essentially these messages can be gone.
* we need to decide on a consistency semantics

#### Configurable consistency semantics:
Is it good enough for a leader to take the write?. or do we wait for leader to tell us it replicated the message?
 
* Kafka JVM based and written in scala.
Native java and Scala Api's (Akka option)
Binary Wire protocol (if u dont see your language of choice you can start one)
Start atleast 3 nodes and u can grow from there.


Zookeeper
---------
is a centralized servie for maintaining configuration information,
naming, providing distributed synchronization and providing group services.

Highly available system
Manages shared state of any kind
transaction control
Lock management.

#### About:
Written in Java
Official apis in C and Java
In memory (On heap)
need a minimum of three nodes (ensemble or chorum)
All of the nodes participate (single master but all participate)- leader and follower nodes

Lets imagine a client is doing a read. he can read from any node
follower or leader.

* Write can be done to a leader or a follower.
* write is not going to succeed until leader propogates this and confirms that right is succeded.
* Leader is going to look for a majority acceptances to say write succeded

* Now what if some one snuck in a read during the propogation of write? we do get stale data.
* but there is eventual consistency. no gurantee to see as soon as write happened.

#### Data Model
* it looks jsut like a file system
* we have a root/ and we can have different nodes under it
* /Denver/lock15
* /Sebastapol/lock21/status
These are called Znode. 

* They exist in hierarchical structure ( a byte array- max 10K)
* They are timestamped.
* They have ACL (who is able to read or write to a znode.)
* We need to authenticate since we have ACLS with zookeeper.
* Nodes are versioned. they need not have children but they may too.
* Persistent or session -ephemeral nodes are possible ( not allowed to have childrenas they die after session)
Counting Znodes.

* Sessions are simply connections between the client and node in the ensemble
* Ephemeral nodes live and die after a session
* one time trigger on a znode value or children
* Happens asynch
* guaranteed to be seen by the client before data change is seen by the client.
  







