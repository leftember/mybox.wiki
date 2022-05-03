System design preparation

A system design session typical includes,
1. Requirement clarification (you can't design a google within 45 minutes, so narrow down, way down)
2. Back of the envolope estimation
    - Traffic(scale)
    - Data(storage)
    - Network (bandwidth
3. Interface definition
4. Data model
5. High level design
6. Detailed desgin
7. Bottleneck and solution

________________________

# LB
- Balance algorithm
  - Round robin
  - Weighted Round robin  
  - Least response time
  - Least connection count
  - IP hash
  - URL hash
- Balance load
- Health check

# Cache
- Type
    - Application server cache, not friendly behind load balancer
    - Distributed cache, use hash function to figure where is the cache
    - Global cache
    - CDN, for large amount of static media data
- Cache invalidatiaon
  - Write-through cache
  - Write around cache
  - Write back cache
- Cache eviction policy
  - FIO, LIFO, Most Recently Used, Least Frequently Used, Random Replacement
  - **LRU** is best choice

# Sharding
- Break up a big database into many smaller parts(data is too huge).
- Algorithms
    - Horizontal partitioning
    - Vertical partitioning
    - Directory based partitioning
- Sharding criteria
    - Hash based, using hashcode on any entity value
    - List partitioning, e.g. Regions, APAC, EMEA, AMEA
    - Round robin partitioning
    - Composite partitioning: combining any above schemes
- Sharding challanges
    - ACID compliance (atomic, consistenecy, isolation, durability)
    - Joins inefficient

# Indexes
- Improve the performance of data retrieval
- Slower writes but for the benefit of faster read, extra cost to maintain index during write action
- Indexes is not free, it comes with overhead
- Type
    - Ordered indexing, column is sorted
    - Hash indexing

# Proxy server
f

# Message queue
Asynchronous communication used in serverless and microservices architectures, not limited to service-to-service. Apache Kafka.

Message queue is only deleted after it is processed. It is typically only processed once. 

# Database
- SQL, MySQL, Oracle, SQLite, Postgresql, SQL server
- NoSQL, schemas are dynamic, most of NoSQL sacrifice ACID compliance for performance and scalability, designed for multiple data servers, easy for horizontal scalability
    - Key-value sotres, Redis, Voldemart, Dynamo
    - Document DB, MongoDB, CouchDB
    - Wide-column DB, Cassendra, HBase
    - Graph DB, Neo4j, InfiniteGraph

# Apache Hadoop
Inspired by Google Map Reduce & Google file system.
- HDFS, Hadoop distributed file system. It doesn't allow change, facilitate dymanic storage. Suitable for write-once, read many times.
- Hadoop map reduce
- HBase is after Google's BigTable, is a NoSQL column-oriented DB. It can be used as input/output of MapReduce job
- Zookeeper, coordinate between distributed applications.
    - Configuration
    - Naming
    - Synchronization
    - Group service, leader selection
    - Replication, one leader, other are followers, when leader is down, next follower will be new leader
    - Client connect to only one server
    - Consistency guarantee

# CAP theorem
- Consistency, every read receives the most recent write or an error.
- Availability, every request receives a (non-error) response, without the guarantee that is contains the most recent write
- Partition Tolerance, the system continues to operate despite an arbitrary number of messages being dropped (or delayed_ by the network between ndoes.

# One Drive/ Dropbox
- Split files into small chunk
- Notification of changes
- Synchronization

# Pastebin.com
- 100k users per day,  150 read/s, 1500 write/s. 10MB max, average 100kb. 10 GB per day
- Blob storage(Amazon S3) or DB (NoSQL)?? or hybrid
- Dynamic loading for big data
- Data entry design
- Memcached support cluster, is a good candidate for caching
- Show small preview data first to improve UX
- Distributed Key Generating System, server can get a batch of keys and use them, don't need to retrieve one by one
- How to avoid key collision, use milli sec time stamp + node id + local counter to generate id
- Cleanup service, aync, to do clean up after expiration

# tinyurl.com
- short url choice
    - B62, 7 bits has 3,521,614,606,208. 3.5 trillion.

    - MD5 hash, can use, but has too long result, lots of collision

# Massive multiplayer online gaming backend
- LB
- Login Server
- World Server
- Game Server
- DB
- Proxy/Connection server, for decoding, decryption, decompression

# Twitter
- Write 600 writes/sec, Read 6000 tweets/sec
- No need to do strict consistency
- Storage is cheap
- Cache
    - Memcached is fast, strictly in memory, only support strings. can be clustered, excels at horizontal scale. 1 MB size.
    - Redis, remote dict server, can support complex data type, such as hash, set, list. It can leverage disk if needed, but slower than memcached. 512 MB size. Data can be persisted into disk.
- Normal user cases and celebrity cases (timeline contains fanout home timeline + celebrity timelines), so everything is cached in Redis
- Trends \#hashtag, e.g. 100 in 5 minutes is much more important than 10,000 in a month
- Scatter & gather (divide and conquer)
- [Excalidraw](https://excalidraw.com/#json=Em_i08Y096kt3pEkGd6kO,5ABNu7M5YAtt-hIHl6KfXA)
- Scalable? Highly available? Highly performant? Durable? 

# Whatsapp, real time messaging service
- real time communication, can't afford data lost
- Acknowledegmant status, sent, delivered, read
- Damage = severity * frequency
- Encryption symmetrical encrpytion vs asymmetrical
- [Excalidraw](https://excalidraw.com/#json=-t1i2gb4IvDCk1fMOq2zL,a_W80gKMo2UqfaJPaTPl9A)

# Web crawler
- Site mapping, for page rank? or site reputaion
- Filter, such as .mp3, .jpeg, .css or something to fitler to only html
- Politeness, priority/recrawl/freshness
- Heap aka priority queue, implemented politeness, delay, priority
- Debate between update vs deplicate
- Bloom filter to check if visited, bloom filter can generate false postive, but no false negative.
- Near contect detection, simhash used by google
- Storage
    - BigTable
    - S3 or Min IO
    - HFDS
    - HFDS-Federation
    - ClusterFS
    - OrageFS
    - XtreemFS
 - [Excalidraw](https://excalidraw.com/#json=Wo6pQ8G8g1VxkDhFa8jlA,NUtbaqEAJaYbIhEH69S8pA)

# Realtime DB (in memory database)
in memory DB is 10 times faster than SSD disk, 80 times faster than HDD
- No need serialization
- WAL file for recovery or rebuild
- But high cost
- AVL tree inMem DB vs B+ tree or RMDBS
- Not using hash, because of hash doesn't support range query, or min, max etc query

# large scale, low latency DB
- HBase for write intense work
- Discuss the characters and challenges for the problem

# distributed file storage
- s


